# Discount Calculator

This repository provides a simple Python script to calculate the final price of an item after applying a discount. The script will apply the discount only if the discount percentage is **20% or higher**; otherwise, it returns the original price.

## Features

- Calculates final price after discount.
- Applies discounts only when the percentage is 20% or greater.
- Handles invalid user input gracefully.
- Easy to use via command-line prompts.

## How It Works

1. The user is prompted to enter the original price of the item.
2. The user enters the discount percentage.
3. If the discount percentage is **20 or above**, the script applies the discount and displays the final price.
4. If the discount percentage is **less than 20**, no discount is applied, and the original price is displayed.

## Usage

1. Make sure you have Python installed on your system (Python 3 recommended).
2. Save the following code in a file, e.g., `discount_calculator.py`:

    ```python
    def calculate_discount(price, discount_percent):
        """
        Calculate the final price after applying a discount.

        Parameters:
        - price (float): Original price of the item.
        - discount_percent (float): Discount percentage.

        Returns:
        - float: Final price after discount if discount_percent >= 20,
                otherwise returns the original price.
        """
        if discount_percent >= 20:
            discount_amount = (discount_percent / 100) * price
            final_price = price - discount_amount
            return final_price
        else:
            return price

    # Prompt user for input
    try:
        price = float(input("Enter the original price of the item: "))
        discount_percent = float(input("Enter the discount percentage: "))

        final_price = calculate_discount(price, discount_percent)

        if discount_percent >= 20:
            print(f"Discount applied. Final price: ${final_price:.2f}")
        else:
            print(f"No discount applied. Final price: ${final_price:.2f}")
    except ValueError:
        print("Please enter valid numeric values for price and discount.")
    ```

3. Run the script from your terminal:

    ```bash
    python discount_calculator.py
    ```

## Example

```
Enter the original price of the item: 100
Enter the discount percentage: 25
Discount applied. Final price: $75.00
```

```
Enter the original price of the item: 100
Enter the discount percentage: 10
No discount applied. Final price: $100.00
```

## License

This project is licensed under the MIT License.
