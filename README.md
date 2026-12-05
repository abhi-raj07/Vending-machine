# Vending-machine
Code for a simple vending machine 
from decimal import Decimal, InvalidOperation

products = {
    "1": {"name": "Water", "price": Decimal("1.25"), "stock": 5},
    "2": {"name": "Chips", "price": Decimal("1.50"), "stock": 4},
    "3": {"name": "Soda", "price": Decimal("2.00"), "stock": 3},
}

balance = Decimal("0.00")


def show_menu():
    print("\n--- Vending Machine ---")
    for number, item in products.items():
        print(
            f"{number}. {item['name']} — "
            f"${item['price']:.2f} ({item['stock']} in stock)"
        )
    print("M. Add money")
    print("Q. Quit")


while True:
    print(f"\nYour balance: ${balance:.2f}")
    show_menu()
    choice = input("Choose an option: ").strip().upper()

    if choice == "Q":
        print(f"Returning ${balance:.2f}. Goodbye!")
        break

    if choice == "M":
        try:
            amount = Decimal(input("Enter an amount to add: $").strip())
            if amount <= 0:
                print("Please enter an amount greater than zero.")
            else:
                balance += amount
                print(f"Added ${amount:.2f}.")
        except InvalidOperation:
            print("Please enter a valid amount.")
        continue

    if choice not in products:
        print("That isn't a valid option.")
        continue

    item = products[choice]

    if item["stock"] == 0:
        print(f"Sorry, {item['name']} is out of stock.")
    elif balance < item["price"]:
        print(f"Please add ${item['price'] - balance:.2f} more.")
    else:
        balance -= item["price"]
        item["stock"] -= 1
        print(f"Dispensing {item['name']}!")
