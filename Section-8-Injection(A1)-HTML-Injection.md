# Intro: 

HTML injection is also reffered to as *Virtual Defacement*. The attack is possible with an injection vulnerability in the web app, for instance when the app does not handle user supplied data properly. This attack would require an amount of social engineering to be involved. We use the HTML to modify the contents of a page.

![image](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/4103ffb8-f7c2-4677-8282-e75b9abbe928)

![image](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/15cd9108-7578-43de-9b73-2d7aba75e927)

## Mitigations:

- Use `htmlspecialchars()` to encode special characters
- Input sanitization
- Use secure PHP Frameworks