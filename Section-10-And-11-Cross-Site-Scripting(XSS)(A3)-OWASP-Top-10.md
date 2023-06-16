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


### Example:

![Screenshot 2023-06-15 at 17 13 00](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/b75742ea-373a-49b1-8699-412c7d18a82c)

![Screenshot 2023-06-15 at 17 12 33](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/117cb1b2-52ea-44e0-9652-e04c2a86ef74)

![Screenshot 2023-06-15 at 17 13 19](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/ec5fbaae-280f-4904-9c30-e0f03d696519)

### Exploitation:

This attack requires social engineering methods. In order for us to exploit the vulnerability we have to trick the users into checking a specially crafted link. This link will contain a XSS payload that will exploit the vulnerability:

```
http://example.com/search.php?keyword=<script>//malicious code;</script>
```

<img width="860" alt="Screenshot 2023-06-16 at 09 33 36" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/81ffef84-bbbc-4bf0-861b-8318578e810b">

<img width="875" alt="Screenshot 2023-06-16 at 09 34 10" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/4c0ffec8-a35e-40dd-8cb4-260939a24746">

## Stored XSS:

Also known as *Persistent XSS* is a type of cross-site scripting in which the user-supplied data will be stored in the server. The script is injected by an attacker and it will be included on normal pages displayed to other users. The most common example of this is an online forum or a comment section in a web app.

### Reflected vs Stored:

- Stored is less common than Reflected
- It is more dangerous type of cross-site scripting, because the payload remains on the page
- The Stored method does not require social engineering

<img width="875" alt="Screenshot 2023-06-16 at 09 41 42" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/f4a046c4-de58-4775-ba12-fa7b7c931c28">

<img width="875" alt="Screenshot 2023-06-16 at 09 41 54" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/4d438991-cf19-42e9-8346-d3e175f3df3c">

<img width="875" alt="Screenshot 2023-06-16 at 09 42 16" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/96a50e6d-25a1-4114-ad04-89aac5b4c54c">

<img width="875" alt="Screenshot 2023-06-16 at 09 42 27" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/ee766b49-3092-47e1-ab61-24c509fbab09">

<img width="875" alt="Screenshot 2023-06-16 at 09 42 56" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/d74b66bd-dfb3-49ba-91e0-f802ccbe59ab">

### Testing:

<img width="875" alt="Screenshot 2023-06-16 at 09 43 32" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/4d0e7464-7e15-4bf3-9558-189d65773fb5">

### Exploitation:

In stored XSS the victims don't need to click on any specially crafted link. They simply have to visit the webpage which loads the script injected by the attacker.

<img width="875" alt="Screenshot 2023-06-16 at 09 44 44" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/4a5e277d-be79-42b3-b199-1b18136ca8eb">

<img width="875" alt="Screenshot 2023-06-16 at 09 45 05" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/1b512c12-88bf-4da1-a4d9-8fdd73873c32">

<img width="875" alt="Screenshot 2023-06-16 at 09 45 35" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/1b8737e3-fa6d-4c35-bfcd-0435e2c5f8c1">

<img width="875" alt="Screenshot 2023-06-16 at 09 45 45" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/e976b686-c915-465c-b0ff-fed60f9c7c75">

<img width="875" alt="Screenshot 2023-06-16 at 09 46 03" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/54c20ca5-be0f-4a33-9598-c8239f43aaa7">

# Prevention Of Cross-Site Scripting Attacks:

<img width="875" alt="Screenshot 2023-06-16 at 09 47 50" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/3ea4b222-07d7-4b04-a325-57b8315cfee0">

<img width="875" alt="Screenshot 2023-06-16 at 09 48 16" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/10c2abdd-f8ad-4110-9d56-fb7ec8741872">

<img width="875" alt="Screenshot 2023-06-16 at 09 48 48" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/2f7962c8-3f27-4eaa-a406-25214b3f5baa">

<img width="875" alt="Screenshot 2023-06-16 at 09 49 08" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/2712f967-25c3-41ba-8d90-4fa1172d3f78">

<img width="875" alt="Screenshot 2023-06-16 at 09 49 44" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/1aa53a51-4e06-4aef-a40e-dbe2448faa4a">

