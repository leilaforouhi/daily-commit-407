
import json
from datetime import date
from pathlib import Path

FILE = Path("water_data.json")


def load_data():
    if FILE.exists():
        try:
            return json.loads(FILE.read_text(encoding="utf-8"))
        except (json.JSONDecodeError, OSError):
            print("خطا در خواندن اطلاعات.")
    return {"goal": 2000, "records": {}}


def save_data(data):
    FILE.write_text(
        json.dumps(data, ensure_ascii=False, indent=2),
        encoding="utf-8"
    )


def add_water(data):
    try:
        amount = int(input("مقدار آب مصرف‌شده (میلی‌لیتر): "))

        if amount <= 0:
            print("مقدار باید بیشتر از صفر باشد.")
            return

    except ValueError:
        print("لطفاً یک عدد معتبر وارد کنید.")
        return

    today = date.today().isoformat()
    records = data["records"]

    records[today] = records.get(today, 0) + amount
    save_data(data)

    print(f"{amount} میلی‌لیتر ثبت شد.")


def set_goal(data):
    try:
        goal = int(input("هدف روزانه به میلی‌لیتر: "))

        if goal <= 0:
            print("هدف باید بیشتر از صفر باشد.")
            return

    except ValueError:
        print("عدد نامعتبر است.")
        return

    data["goal"] = goal
    save_data(data)

    print("هدف روزانه تغییر کرد.")


def show_today(data):
    today = date.today().isoformat()
    consumed = data["records"].get(today, 0)
    goal = data["goal"]

    percentage = consumed / goal * 100
    remaining = max(0, goal - consumed)

    print("\n--- گزارش امروز ---")
    print(f"مصرف آب: {consumed} میلی‌لیتر")
    print(f"هدف روزانه: {goal} میلی‌لیتر")
    print(f"درصد پیشرفت: {percentage:.1f}%")
    print(f"مقدار باقی‌مانده: {remaining} میلی‌لیتر")

    if consumed >= goal:
        print("تبریک! به هدف روزانه رسیدید.")
    else:
        print("هنوز به هدف روزانه نرسیده‌اید.")


def show_history(data):
    records = data["records"]

    if not records:
        print("هنوز اطلاعاتی ثبت نشده است.")
        return

    print("\n--- تاریخچه مصرف آب ---")

    for day in sorted(records, reverse=True):
        print(f"{day}: {records[day]} میلی‌لیتر")


def main():
    data = load_data()

    while True:
        print("\n1. ثبت مصرف آب")
        print("2. تغییر هدف روزانه")
        print("3. گزارش امروز")
        print("4. تاریخچه مصرف")
        print("5. خروج")

        choice = input("انتخاب: ").strip()

        if choice == "1":
            add_water(data)
        elif choice == "2":
            set_goal(data)
        elif choice == "3":
            show_today(data)
        elif choice == "4":
            show_history(data)
        elif choice == "5":
            break
        else:
            print("گزینه نامعتبر است.")


if __name__ == "__main__":
    main()
