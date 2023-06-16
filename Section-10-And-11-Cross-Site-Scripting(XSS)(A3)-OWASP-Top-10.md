# Intro:

Cross-site scripting also knows as XSS is one of the most common web app vulnerabilities. This occurs when a web app includes user provided data in web pages without sanitisation. The vulnerability allows attackers to inject malicious client-side scripts into web pages displayed to other users. 

![Screenshot 2023-06-15 at 17 06 25](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/5c63040d-343e-4c26-a904-5bdf4d37f1b9)

![Screenshot 2023-06-15 at 17 06 56](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/9da1930a-4712-4ae1-99c7-638559ff73d2)

![Screenshot 2023-06-15 at 17 08 00](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/484f1096-7a9b-4bed-81d8-b020ba72fff5)

![Screenshot 2023-06-15 at 17 08 10](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/dc8e4c05-91f1-40e5-b11b-c7174b4b2a3c)

There are three types of XSS injection:
- Reflected
- Stored
- DOM

## Impacts:

Here are some of the impacts that can occur from XSS injection:
- Hijacking accounts
- Deface websites
- Redirect users to a malicious page
- DDOS attacks
- Exploiting browser vulnerabilities

## Reflected XSS:

Reflected XSS is also known as *Non-persistant* XSS and it is more common than the stored XSS injection. 

This occurs when user-provided data is immediately included(reflected) in the result page.

![Screenshot 2023-06-15 at 17 12 09](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/30434321-c69f-4bcf-98c0-8543def441aa)


## Example:

![Screenshot 2023-06-15 at 17 13 00](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/b75742ea-373a-49b1-8699-412c7d18a82c)

![Screenshot 2023-06-15 at 17 12 33](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/117cb1b2-52ea-44e0-9652-e04c2a86ef74)

![Screenshot 2023-06-15 at 17 13 19](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/ec5fbaae-280f-4904-9c30-e0f03d696519)

## Exploitation:

This attack requires social engineering methods. In order for us to exploit the vulnerability we have to trick the users into checking a specially crafted link. This link will contain a XSS payload that will exploit the vulnerability:

```
http://example.com/search.php?keyword=<script>//malicious code;</script>
```

<img width="860" alt="Screenshot 2023-06-16 at 09 33 36" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/81ffef84-bbbc-4bf0-861b-8318578e810b">

<img width="875" alt="Screenshot 2023-06-16 at 09 34 10" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/4c0ffec8-a35e-40dd-8cb4-260939a24746">
