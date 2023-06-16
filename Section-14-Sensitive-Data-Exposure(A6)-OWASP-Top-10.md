# Intro:

Sensitive data exposure happens when data such as passwords, credit card details SSN or banking details get exposed to an attacker due to the lack of security measures. The most common flaw is not encrypting the data while transmitting and storing it.

## Causes:
- Not encrypted during transit or storage
- Outdated cryptography algorithms
- Missing browser headers
- Faulty key management
- No input sanitisation

<img width="875" alt="Screenshot 2023-06-16 at 17 04 55" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/8233225e-09d2-41f8-8eb0-3e959eef52c0">

## Mitigations:
- Ensure PHP implementation being used has a proper working mhash
- PHP has a proper mcrypt extension
- Avoid vulnerable libraries
- Use a stable version of PHP
- Use proper key management
- Passwords need to be stored with proper encryption/hashing
- Autocomplete is disabled on forms
- Use strong ciphers

# Real Word Attacks:

<img width="875" alt="Screenshot 2023-06-16 at 17 10 04" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/9f95d251-fc4f-4f51-a8b9-58ba1d831ab2">
