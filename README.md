# 2.3-Data-Types
1. Declare Core Data Types and Inspect with type()
Create an int, float, str, and bool, then print each value alongside type(...):

Python
age = 20
gpa = 8.75
name = "Riya"
has_spotify = True

print(age, type(age))
print(gpa, type(gpa))
print(name, type(name))
print(has_spotify, type(has_spotify))
2. Convert String Prices to Floats and Sum Them
Use a for loop with float() to convert each string price before adding it to a running total:

Python
prices_str = ["199.99", "349.50", "120.00"]
total = 0.0

for price in prices_str:
    total += float(price)

print(f"Total sum: {total:.2f}")  # 669.49
3. Check Offer Eligibility with is_offer_eligible(amount)
Compare amount to 500 using greater than or equal to (>=) and test with both integers and floats:

Python
def is_offer_eligible(amount):
    return amount >= 500


print(is_offer_eligible(500))     # True (int)
print(is_offer_eligible(350))     # False (int)
print(is_offer_eligible(499.99))  # False (float)
print(is_offer_eligible(500.0))   # True (float)
4. Mask a Phone Number Using String Conversion and Slicing
Convert the integer phone number with str(), then slice the last four characters ([-4:]) and prepend six asterisks ("*" * 6):

Python
phone = 9876543210
phone_str = str(phone)
masked_phone = "*" * (len(phone_str) - 4) + phone_str[-4:]

print(masked_phone)  # ******3210

1. Implicit vs. Explicit CastingImplicit casting (type coercion): Python automatically converts one numeric type to another during an operation so precision is not lost—most commonly upgrading an int to a float when mixed in arithmetic (for example, 5 + 2.5 evaluates to 7.5, a float). Note that Python does not implicitly convert strings to numbers ("5" + 2 raises a TypeError).Explicit casting: You manually convert a value to a target type using built-in constructors such as int(), float(), str(), or bool()—for example, int("42") or float("19.99").2. Common Type Conversion ErrorsValueError on invalid literals: Passing text that cannot be parsed as the target type raises ValueError. For example, int("3.14") fails because "3.14" has a decimal point (cast to float first: int(float("3.14"))), and int("abc") or float("₹199") fails because non-numeric characters are present.TypeError on unsupported types: Passing a container like int([1, 2]) or a complex/unconvertible object to int() or float() raises TypeError. Mixing a str and int with + (such as "Score: " + 95) also raises TypeError because Python will not implicitly cast 95 to "95".Silent truncation or precision loss: int(3.9) truncates toward zero to 3 rather than rounding, and floating-point numbers (0.1 + 0.2) can introduce tiny binary representation differences when formatted or compared.3. How Truthiness Works in PythonIn boolean contexts (such as if statements or bool(x)), every Python object has a truthy or falsy value. Most objects are truthy unless they are explicitly defined as falsy.CategoryFalsy Values (bool(x) is False)Truthy Values (bool(x) is True)BooleansFalseTrueNumbers0, 0.0, 0j (and Decimal("0"), Fraction(0, 1))Any non-zero number (1, -5, 0.01, -3.14)Strings & Bytes"" (empty string), b""Any non-empty string, including " " (a space) or "False" or "0"Collections[], {}, (), set()Non-empty lists, dicts, tuples, or sets (even [False] or [0])NoneNone—A classic gotcha: bool("False") and bool("0") are True because both are non-empty strings. To parse boolean text safely, check explicitly (for example, text.strip().lower() == "true").
