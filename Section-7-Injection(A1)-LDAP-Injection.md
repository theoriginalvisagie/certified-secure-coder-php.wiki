# Intro:

LDAP or otherwise known as **Light Weight Directory Access Protocol** is used to access and update information in a directory which is built on the X.500 model. It includes the operations used to establish and disconnect a session form the server. 

The injection is similar to SQL injections where the attack is based to exploit the web app that constructs LDAP statements that are based on user input.

The LDAP injection occurs when there is a faulty input sanitization which the attacker could use to modify the LDAP statements using local proxy.

![image](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/de10f729-1fb3-4a44-892f-cebfc54303e2)

![image](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/3aaf3f30-fa58-4046-b741-f9dde51890b1)

## Mitigations:

- Proper input validation
- Use of regex would be a better option for input validation
- Appropriate permission on user objects should be set
- Disabling anonymous access to the directory objects
- Filtering of data going out.
- Implementation of proper access control on data that is within the LDAP directory.
