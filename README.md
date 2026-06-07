# Building-a-Secure-Password-Generator-in-Python


## Introduction

Passwords are the first line of defense for protecting online accounts and sensitive information. Many beginners use Python's `random` module to generate passwords, but for security-related applications, Python provides the `secrets` module, which is designed for generating cryptographically secure random values.

According to the official Python documentation, the `secrets` module should be preferred over `random` when generating passwords, authentication tokens, and other security-sensitive data because it uses stronger sources of randomness provided by the operating system.

## Features

* Custom password length
* Uppercase letters
* Lowercase letters
* Numbers
* Symbols
* Cryptographically secure randomness

## Source Code

```python
import string
import secrets

def generate_password(length=16):
    alphabet = (
        string.ascii_lowercase +
        string.ascii_uppercase +
        string.digits +
        "!@#$%^&*()_+-="
    )

    password = ''.join(
        secrets.choice(alphabet)
        for _ in range(length)
    )

    return password

if __name__ == "__main__":
    length = int(input("Password Length: "))
    print("Generated Password:")
    print(generate_password(length))
```

## How It Works

The program creates a collection of characters including letters, digits, and symbols. It then uses `secrets.choice()` to randomly select characters and build a password of the desired length.

## Example Output

```text
Password Length: 16

Generated Password:
T8#nV2@qLp5!Zx7K
```

## Conclusion

Using the `secrets` module is a simple but important improvement over the traditional `random` module when creating password generators. It provides stronger randomness and is better suited for security-focused applications.

## License

MIT License
