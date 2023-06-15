# Intro: 

SSI are the directive that are present on the web app that get used to feed an HTML document with dynamic content. The web server first analyses the SSI before supplying the page to the end user.

The attack allows the exploitation of a web app by injecting scripts in the HTML pages or even by remotely executing arbitrary codes. It could be easily exploited through the manipulation of SSI in use on the web app or by forcing it to use it through user input fields. 

## Attack:

The SSI directive are injected in the input fields and are then passed to the web server. The webserver parses them and then executes the directives before supply the page. The result of this attack will be seen when the page gets loaded again.

![image](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/bc2ebca5-5e35-4617-8075-1a8026164ba9)

## Mitigations:

- Disable SSI execution on  pages that don't require it.
- Encoding the user supplied data before passing it to the page with SSI Execution Permissions
- Usage of **SUExec[5]** to make pages execute only as the owner of the file and not that of the web server.