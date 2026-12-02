# Вариант 1. Обработка заказов интернет-магазина
# Студент: ____________  Группа: ____________
# Что делает: принимает список заказов, считает скидку, итог, статус.

ORDERS_FILE = "orders.txt"

# Ставки скидок — источник: договорённость с отделом продаж (акт от 01.11.2026)
DISCOUNT_HIGH_RATE = 0.15
DISCOUNT_LOW_RATE = 0.05
# Пороги суммы заказа — источник: прайс-лист, раздел «Скидки» (ред. 2026)
DISCOUNT_HIGH_THRESHOLD = 5000
DISCOUNT_LOW_THRESHOLD = 1000

# Коды статусов — источник: схема БД, таблица order_status
STATUS_READY = 2
STATUS_PROCESSING = 1


def load_orders(path):
    with open(path, "r", encoding="utf-8") as file:
        lines = file.read().splitlines()
    return [line for line in lines if line.strip()]


def parse_order(line):
    parts = line.split(",")
    try:
        order_id = int(parts[0])
        amount = float(parts[1])
        status = int(parts[2])
    except (ValueError, IndexError) as exc:
        raise ValueError(f"Некорректная строка заказа: {line!r}") from exc
    return {"id": order_id, "amount": amount, "status": status}


def apply_discount(total):
    if total > DISCOUNT_HIGH_THRESHOLD:
        total = total - total * DISCOUNT_HIGH_RATE
    elif total > DISCOUNT_LOW_THRESHOLD:
        total = total - total * DISCOUNT_LOW_RATE
    return total


def calc_final(orders):
    results = []
    for order in orders:
        if order["status"] == STATUS_READY:
            status_text = "готово"
        elif order["status"] == STATUS_PROCESSING:
            status_text = "в обработке"
        else:
            status_text = "отменён"
        final_amount = apply_discount(order["amount"])
        results.append(
            {"id": order["id"], "status": status_text, "final": round(final_amount, 2)}
        )
    return results


def save_report(results, path):
    with open(path, "w", encoding="utf-8") as file:
        for result in results:
            line = f"{result['id']};{result['status']};{result['final']}\n"
            file.write(line)


def print_summary(results):
    total = sum(result["final"] for result in results)
    avg = total / len(results) if results else 0.0
    print(f"Заказов: {len(results)}")
    print(f"Сумма: {total:.2f}")
    print(f"Средний чек: {avg:.2f}")


def status_label(status):
    if status == STATUS_READY:
        return "готово"
    if status == STATUS_PROCESSING:
        return "в обработке"
    return "отменён"


def batch_final(orders):
    out = []
    for order in orders:
        final_amount = apply_discount(order["amount"])
        out.append(round(final_amount, 2))
    return out


def totals_by_status(results):
    totals = {}
    for result in results:
        status_text = result["status"]
        if status_text not in totals:
            totals[status_text] = 0.0
        totals[status_text] += result["final"]
    return totals


def main():
    lines = load_orders(ORDERS_FILE)
    orders = [parse_order(line) for line in lines]
    results = calc_final(orders)
    save_report(results, "report.txt")
    print_summary(results)


if __name__ == "__main__":
    main()
