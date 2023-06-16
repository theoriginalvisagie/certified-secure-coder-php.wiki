# Intro:

Cross-site Request Forgery(CSRF) is a vulnerability in which an attacker's website forces the victim's browser to send malicious requests to the vulnerable website in which the victim is currently authenticated.

It occurs when a web app fails to differentiate between legit user requests and requests initiated by a malicious page. 

This attack requires a form of social engineering to implement

<img width="875" alt="Screenshot 2023-06-16 at 17 40 44" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/82ef205f-de21-441c-b092-83fd1d0f2a81">

<img width="875" alt="Screenshot 2023-06-16 at 17 41 45" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/f9c50ea5-f331-4be0-8518-adf93f903cb6">

<img width="875" alt="Screenshot 2023-06-16 at 17 42 45" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/f862cae9-d134-43ba-93a1-81ad63c7ed42">

<img width="875" alt="Screenshot 2023-06-16 at 17 43 58" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/9a2c788b-8d61-481b-9c2a-4279535b7a10">

<img width="875" alt="Screenshot 2023-06-16 at 17 44 45" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/d6f5055f-3310-476c-b614-b38453bc376d">

# Example:

<img width="875" alt="Screenshot 2023-06-16 at 17 45 20" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/61adb8a1-a652-4670-90b1-d6fa16e1ce63">

<img width="875" alt="Screenshot 2023-06-16 at 17 45 43" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/66f44a66-4c9a-482f-9d1f-df9565e3e649">

<img width="875" alt="Screenshot 2023-06-16 at 17 46 03" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/113ddde6-6c8f-4b24-b9bf-9a51571ed320">

<img width="875" alt="Screenshot 2023-06-16 at 17 46 34" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/0001cf2a-2af1-41f4-b9f5-a7e8bcbfd427">

# Example 2:

<img width="875" alt="Screenshot 2023-06-16 at 17 47 06" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/37edbf1b-6dd0-4187-a85f-ac2af6229cf8">

<img width="875" alt="Screenshot 2023-06-16 at 17 47 26" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/2a26e632-90d4-4b92-9b55-dafd240c00f7">

<img width="875" alt="Screenshot 2023-06-16 at 17 47 48" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/cf2f63fb-b8a5-4cf8-98d9-48939e935919">

# Prevention:

Here are the major prevention methods:
- Synchroniser Token Pattern
- Challenge Response
- NO XSS

## Synchroniser Token Pattern:

This is considerd as the best prevention method.
- A challenge token is embedded by the web app in all HTML forms and verified on the server side
- The token should be a unique cryptographic value for every HTTP request and it should be random
- The token will be stored in the users session so that the server can verify it.

<img width="875" alt="Screenshot 2023-06-16 at 17 55 15" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/1f54edab-602c-4a89-b2c7-8711b4f2b739">

Here is an example code snippet for generating the token.
```php
$token = sha1(uniqid(mt_rand(0,100000)));
$_SESSION['token'] = $token;
```

Example of adding token to a form:
```html
<form method='POST' action='request.php'>
<input type='text...
...
<input type='hidden' name='token' value='<?php echo $_SESSION['token']?>'
</form>
```

Validation of a token:
```php
if(isset($_POST['toke']) && $_SESSION['token'] == $_POST['token']){
  //Process request
}else{
  // Do Nothing
}

**NB** Do research to make sure to use the latest ways of generating a token.

## Challenge Response:

In Sensitive function such as money transfers or password change it is better to add additional authentication. The following are some examples of the *Challenge Response* options:
- Two Factor Authentication
- Re-authentication
- CAPTCHA

## No XSS:

Cross site scripting allow attackers to bypass CSRF defences. A XSS payload can read the HTML page and obtain the CSRF token