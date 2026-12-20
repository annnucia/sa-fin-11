# Критерии приёмки прототипа

## 1. Что принимаем

Принимаем недельный прототип сценария подтверждения подозрительной операции.

Главное требование:

**BT-1. Клиент должен иметь возможность подтвердить подозрительную операцию в мобильном приложении. Ответ клиента передаётся в антифрод как дополнительный сигнал, но сам по себе не разрешает операцию автоматически.**

Подробная задача:

- [Задача на прототип](task.md)

Материалы:

- [Sequence ключевого сценария](../materials/images/sequence_key_scenario.png)
- [C2 вариант A](../materials/images/c2_variant_a.png)
- [ERD процесса подтверждения](../materials/images/erd_confirmation.png)
- [PDF с документацией](../materials/architecture.pdf)

## 2. Обязательные критерии приёмки

### AC-1. Позитивный сценарий: клиент подтверждает операцию до истечения срока

**Given** пользователь `client_demo` авторизован в системе  
**And** существует операция:

```text
operation_id: op-1001
case_id: case-1001
case_status: WAITING_FOR_CLIENT
operation_status: HELD
deadline_at: now + 30 minutes
mock_antifraud_mode: ALLOW
```

**When** клиент открывает карточку операции `op-1001`  
**And** нажимает `Подтвердить`  
**And** вводит SCA-код:

```text
1111
```

**Then** система сохраняет успешную проверку mock-SCA:

```text
auth_status: PASSED
```

**And** система сохраняет ответ клиента:

```text
response_type: CONFIRM
response_status: ACCEPTED
```

**And** система получает решение mock-антифрода:

```text
decision_type: ALLOW
```

**And** система переводит кейс в статус:

```text
APPROVED
```

**And** клиент видит сообщение:

```text
Операция подтверждена. Банк разрешил дальнейшую обработку операции.
```

**And** в событиях кейса есть записи:

```text
AUTH_CHECK_PASSED
CLIENT_RESPONSE_RECEIVED
RISK_DECISION_RECEIVED
CASE_CLOSED
```

---

### AC-2. Негативный сценарий: клиент вводит неверный SCA-код

**Given** пользователь `client_demo` авторизован в системе  
**And** существует операция:

```text
operation_id: op-1001
case_status: WAITING_FOR_CLIENT
deadline_at: now + 30 minutes
```

**When** клиент открывает карточку операции  
**And** нажимает `Подтвердить`  
**And** вводит SCA-код:

```text
0000
```

**Then** система показывает ошибку:

```text
Код подтверждения неверный.
```

**And** система не создаёт `client_response`  
**And** система не создаёт `risk_decision`  
**And** статус кейса остаётся:

```text
WAITING_FOR_CLIENT
```

---

### AC-3. Негативный сценарий: срок ответа истёк

**Given** пользователь `client_demo` авторизован в системе  
**And** существует операция:

```text
operation_id: op-1002
case_id: case-1002
case_status: EXPIRED
deadline_at: now - 10 minutes
```

**When** клиент открывает карточку операции `op-1002`  

**Then** система показывает статус:

```text
Срок ответа истёк
```

**And** кнопка `Подтвердить` недоступна.

**When** клиент или тест отправляет прямой запрос:

```text
POST /api/client/operations/op-1002/confirm
```

с телом:

```json
{
  "scaCode": "1111"
}
```

**Then** сервер возвращает:

```text
409 Conflict
```

**And** возвращает сообщение:

```text
Действие недоступно: срок ответа по операции истёк.
```

**And** система не создаёт `client_response`  
**And** система не меняет статус кейса.

---

### AC-4. Проверка прав доступа: оператор не может подтвердить операцию за клиента

**Given** пользователь `operator_demo` авторизован в системе  
**And** существует операция клиента:

```text
operation_id: op-1001
customer_id: customer-001
case_status: WAITING_FOR_CLIENT
```

**When** оператор отправляет запрос:

```text
POST /api/client/operations/op-1001/confirm
```

с телом:

```json
{
  "scaCode": "1111"
}
```

**Then** сервер возвращает:

```text
403 Forbidden
```

**And** возвращает сообщение:

```text
Недостаточно прав для выполнения действия.
```

**And** статус кейса не меняется  
**And** ответ клиента не создаётся.

---

### AC-5. Отказ внешней зависимости: mock-антифрод не отвечает

**Given** пользователь `client_demo` авторизован в системе  
**And** существует операция:

```text
operation_id: op-1003
case_id: case-1003
case_status: WAITING_FOR_CLIENT
deadline_at: now + 30 minutes
mock_antifraud_mode: TIMEOUT
```

**When** клиент открывает карточку операции `op-1003`  
**And** нажимает `Подтвердить`  
**And** вводит SCA-код:

```text
1111
```

**Then** система ждёт ответ mock-антифрода не больше:

```text
5 секунд
```

**And** система сохраняет ответ клиента:

```text
response_type: CONFIRM
response_status: ACCEPTED
```

**And** система создаёт запись об ошибке интеграции:

```text
system_name: MOCK_ANTIFRAUD
call_status: TIMEOUT
```

**And** система переводит кейс в статус:

```text
TECHNICAL_REVIEW
```

**And** клиент видит сообщение:

```text
Ответ принят. Операция находится на проверке. Итоговый статус появится позже.
```

---

### AC-6. Повторный запрос: клиент повторно нажимает `Подтвердить`

**Given** пользователь `client_demo` авторизован в системе  
**And** по кейсу уже есть принятый ответ клиента:

```text
case_id: case-1001
response_type: CONFIRM
response_status: ACCEPTED
```

**When** клиент повторно нажимает `Подтвердить`  

**Then** система не создаёт второй `client_response`  
**And** система возвращает текущий статус кейса  
**And** клиент видит сообщение:

```text
Ответ по операции уже принят.
```

---

### AC-7. Read-only сценарий: оператор видит карточку кейса

**Given** пользователь `operator_demo` авторизован в системе  
**And** существует кейс:

```text
case_id: case-1001
operation_id: op-1001
```

**When** оператор открывает карточку кейса  

**Then** система показывает:

```text
case_id
operation_id
amount
currency
merchant_name
card_mask
case_status
client_response
risk_decision
audit_events
```

**And** оператор не видит активную кнопку `Подтвердить`  
**And** оператор не может изменить статус кейса.

---

## 3. Проверки по тестовой пирамиде

Для недельного прототипа достаточно описанных проверок. Автоматизация желательна, но не обязательна.

### UNIT-1. Модульная проверка правила срока ответа

**Цель:** проверить отдельное бизнес-правило без UI и внешних сервисов.

**Исходные данные:**

```text
case_status: WAITING_FOR_CLIENT
deadline_at: now - 1 minute
action: CONFIRM
```

**Шаги:**

1. Вызвать функцию проверки доступности действия клиента.
2. Передать кейс с истёкшим `deadline_at`.
3. Передать действие `CONFIRM`.

**Ожидаемый результат:**

```text
actionAllowed = false
errorCode = CASE_DEADLINE_EXPIRED
httpStatus = 409
```

---

### INT-1. Интеграционная проверка backend, базы и mock-антифрода

**Цель:** проверить обмен между API, базой и mock-антифродом.

**Исходные данные:**

```text
operation_id: op-1001
case_status: WAITING_FOR_CLIENT
mock_antifraud_mode: ALLOW
scaCode: 1111
```

**Шаги:**

1. Отправить запрос:

```text
POST /api/client/operations/op-1001/confirm
```

с телом:

```json
{
  "scaCode": "1111"
}
```

2. Проверить состояние базы.
3. Проверить ответ API.

**Ожидаемый результат:**

```text
HTTP 200
case_status = APPROVED
client_response.response_type = CONFIRM
risk_decision.decision_type = ALLOW
```

---

### E2E-1. Сквозная проверка пути клиента

**Цель:** проверить путь человека через интерфейс.

**Исходные данные:**

```text
login: client_demo
password: demo
operation_id: op-1001
case_status: WAITING_FOR_CLIENT
mock_antifraud_mode: ALLOW
```

**Шаги:**

1. Открыть страницу входа.
2. Войти как `client_demo`.
3. Открыть список подозрительных операций.
4. Открыть операцию `op-1001`.
5. Нажать `Подтвердить`.
6. Ввести SCA-код:

```text
1111
```

7. Дождаться результата.

**Ожидаемый результат:**

Пользователь видит сообщение:

```text
Операция подтверждена. Банк разрешил дальнейшую обработку операции.
```

В карточке операции отображается статус:

```text
APPROVED
```

---

## 4. Минимальные требования к запуску

Разработчик должен оставить инструкцию запуска в `README.md`.

Подходит любой один вариант:

```text
docker compose up
```

или

```text
npm install
npm run dev
```

или аналогичная команда для выбранного стека.

После запуска должны работать:

```text
/login
/client/operations
/client/operations/:operationId
/operator/cases
/operator/cases/:caseId
```

Seed-данные должны создаваться автоматически.

## 5. Что считается готовым

Прототип принимаем, если выполняются условия:

1. Клиент входит под `client_demo`.
2. Оператор входит под `operator_demo`.
3. Клиент подтверждает `op-1001`.
4. Система сохраняет ответ клиента и решение mock-антифрода.
5. Клиент не может подтвердить `op-1002`.
6. Система корректно обрабатывает тайм-аут mock-антифрода по `op-1003`.
7. Повторное подтверждение не создаёт дубль.
8. Оператор видит read-only карточку кейса.
9. Разработчик оставил инструкцию запуска.
