
# Backend test - Reliable webhook subscription

## Часть (part) 1. Схема данных (Data schema)

### Пользователи (users)
- id (pk)
- email (unique, nullable)
- created_at

Index:
- unique(email) - для поиска пользователя

### Подписки (subscriptions)
- id (pk)
- user_id (fk)
- status (active, expired, pending)
- plan_id
- current_period_end
- created_at

Index:
- unique(user_id) - одна активная подписка
- index(current_period_end) - крон/проверки

### Платежи (payments)
- id (pk)
- user_id (fk)
- subscription_id (fk)
- external_payment_id (unique)
- amount
- currency
- status (pending, succeeded, failed)
- created_at

Index:
- unique(external_payment_id) - идемпотентность
- index(user_id)

### Событие вебхуков (webhook_events)
- id (pk)
- provider
- event_id (unique)
- payload (json)
- status (received, processed, failed)
- created_at

Index:
- unique(event_id)
- index(status)

## Часть (part) 2. Логика обработчика вебхуков (псевдокод) (webhook handler logic)

validate_signature(request)
if invalid -> return 401

event_id = request.event_id
if exists webhook_events(event_id):
    return 200

begin transaction
save webhook_events(status=received)

payment_id = request.external_payment_id
payment = find payment by payment_id
if not exists:
    create payment(status=pending)

if payment.status == succeeded:
    commit
    return 200

validate amount & plan
if invalid:
    mark payment failed
    commit
    return 400

subscription = get or create subscription
extend current_period_end atomically
update payment status succeeded
update webhook_event processed

commit
return 200

## Часть (part) 3.  Маловероятный случай (edge cases)

- Вебхук пришёл дважды -> защита через уникальные ограничения в БД (webhook twice -> unique constraints)
- Вебхук пришёл до создания пользователя -> создаём пользователя в статусе 'pending' (webhook before user -> create 'pending' user)
- Отсутствует email -> используем 'external_payment_id' как основной идентификатор (no email -> rely on 'external_payment_id')
- Сумма не совпадает с планом -> помечаем платёж как 'failed', отправляем алерт (wrong amount -> mark 'failed', alert)
- Вебхук пришёл с большой задержкой -> продлеваем подписку от 'max(now, current_period_end)' (delayed webhook -> extend from 'max(now, current_end)')
- Сервер упал в середине обработки -> повторная доставка вебхук безопасна за счёт идемпотентности (crash mid-process -> retry safe via idempotency)

## Часть (part) 4. Логи и метрики (logs and metrics)

Logs:
- event_id
- external_payment_id
- user_id
- status transitions
- payload hash

Metrics:
- webhook_processed_total
- webhook_failed_total
- payment_duplicates
- subscription_extensions

Alerts:
- spike in failed webhooks
- payment amount mismatch