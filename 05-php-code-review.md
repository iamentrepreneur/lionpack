# 5. Ревью PHP-кода

Исходный обработчик:
```php
$id = $_POST['order_id'];
$date = $_POST['delivery_date'];
$pdo->exec("UPDATE orders SET delivery_date = '$date' WHERE order_id = $id");
echo "OK";
```

## Проблемы и последствия
- SQL-инъекция: оба параметра подставляются в SQL; возможны изменение чужих заказов и другие операции в пределах прав БД. Решение — prepared statements.
- Нет проверки наличия, типа, диапазона ID и существования календарной даты.
- Нет аутентификации и проверки права на конкретный заказ (IDOR).
- Нет проверки бизнес-правил даты относительно актуального адреса.
- Нет проверки статуса заказа; допустимые статусы требуют согласования.
- Нет CSRF-защиты при cookie-аутентификации.
- Нет проверки существования заказа и обработки ошибок PDO; возможен ложный OK.
- Нет защиты от конкурентных изменений адреса или статуса между проверкой и записью.
- Нет структурированного ответа для frontend.

## Исправленный PHP-псевдокод
Вспомогательные функции условны. respond() устанавливает HTTP-статус, возвращает JSON и завершает выполнение. PDO настроен на исключения. Пример предполагает транзакционную БД и адрес в блокируемой записи заказа.

```php
<?php
declare(strict_types=1);
$pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
if ($_SERVER['REQUEST_METHOD'] !== 'POST') {
    respond(405, ['success' => false, 'code' => 'METHOD_NOT_ALLOWED']);
}
$user = getAuthenticatedUser();
if ($user === null) {
    respond(401, ['success' => false, 'code' => 'UNAUTHORIZED']);
}
if (!validateCsrfToken()) {
    respond(403, ['success' => false, 'code' => 'INVALID_CSRF_TOKEN']);
}
$id = filter_var($_POST['order_id'] ?? null, FILTER_VALIDATE_INT,
    ['options' => ['min_range' => 1]]);
$date = $_POST['delivery_date'] ?? null;
if ($id === false || !is_string($date) ||
    !preg_match('/\A[0-9]{4}-[0-9]{2}-[0-9]{2}\z/', $date)) {
    respond(422, ['success' => false, 'code' => 'INVALID_INPUT']);
}
$parsed = DateTimeImmutable::createFromFormat('!Y-m-d', $date,
    new DateTimeZone('Europe/Moscow'));
if ($parsed === false || $parsed->format('Y-m-d') !== $date ||
    !checkdate((int)$parsed->format('m'), (int)$parsed->format('d'), (int)$parsed->format('Y'))) {
    respond(422, ['success' => false, 'code' => 'INVALID_DATE_FORMAT']);
}
try {
    $pdo->beginTransaction();
    $stmt = $pdo->prepare('SELECT * FROM orders WHERE order_id = :id FOR UPDATE');
    $stmt->execute(['id' => $id]);
    $order = $stmt->fetch(PDO::FETCH_ASSOC);
    if (!$order || !canEditOrder($user, $order)) {
        $pdo->rollBack();
        respond(404, ['success' => false, 'code' => 'ORDER_NOT_FOUND']);
    }
    if (!canChangeDeliveryDate($order)) {
        $pdo->rollBack();
        respond(409, ['success' => false, 'code' => 'ORDER_STATUS_CONFLICT']);
    }
    if (!$deliveryDateService->isAvailable($parsed, $order)) {
        $pdo->rollBack();
        respond(422, ['success' => false, 'code' => 'DELIVERY_DATE_UNAVAILABLE']);
    }
    $stmt = $pdo->prepare('UPDATE orders SET delivery_date = :date WHERE order_id = :id');
    $stmt->execute(['date' => $date, 'id' => $id]);
    $pdo->commit();
} catch (Throwable $e) {
    if ($pdo->inTransaction()) $pdo->rollBack();
    logException($e);
    respond(500, ['success' => false, 'code' => 'INTERNAL_ERROR']);
}
respond(200, ['success' => true, 'data' => ['order_id' => $id, 'delivery_date' => $date]]);
```

Prepared statements отделяют данные от SQL. Строгая проверка даты исключает несуществующие даты. Проверка доступа предотвращает изменение чужого заказа; 404 не раскрывает его существование. Единый сервис проверяет правила доставки. Транзакция и блокировка защищают данные заказа при согласованной работе остальных обработчиков; связанные записи и внешние ограничения требуют отдельной синхронизации. Повторное сохранение той же даты не ошибка, даже если rowCount() равен нулю. Исключения логируются без раскрытия технических деталей клиенту.

В реальном OpenCart следует использовать его механизмы маршрутизации, доступа, БД и ответов, учитывать префиксы таблиц, версию, checkout-модули и интеграции. Это иллюстративный код, не готовый модуль и не результат runtime-тестирования.
