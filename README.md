# 1. Variable-length positional arguments (*args)
def total(*numbers):
    return sum(numbers)

print("Total:", total(10, 20, 30, 40, 50))

# 2. Variable-length keyword arguments (**kwargs)
def display_profile(**details):
    for key, value in details.items():
        print(key, ":", value)

print("\nStudent Profile:")
display_profile(name="Arun", roll=101, marks=85)

# 3. Five utility functions
def is_prime(n):
    if n <= 1:
        return False
    for i in range(2, n):
        if n % i == 0:
            return False
    return True

def is_palindrome(n):
    return str(n) == str(n)[::-1]

def factorial(n):
    result = 1
    for i in range(1, n + 1):
        result *= i
    return result

def gcd(a, b):
    while b:
        a, b = b, a % b
    return a

def power(a, b):
    return a ** b

# Calling each function with 3 test inputs
print("Prime :", is_prime(7), is_prime(10), is_prime(13))
print("Factorial :", factorial(3), factorial(5), factorial(0))
print("Palindrome :", is_palindrome(121), is_palindrome(123), is_palindrome(444))
print("GCD :", gcd(12, 18), gcd(20, 30), gcd(7, 9))
print("Power :", power(2, 3), power(3, 2), power(5, 0))
