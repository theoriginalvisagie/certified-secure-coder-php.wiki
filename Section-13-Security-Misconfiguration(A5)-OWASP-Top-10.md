# Intro:

Security Misconfiguration is most of the time cause by a lack of security implementations/secure coding practices. It can happen at any level within the web app be it the, framework, database or server.

## Causes:

- Default config enabled with the framework
- Default user accounts with default credentials
- Default error messages
- Role misconfiguration
- Not updating frameworks/libraries etc
- Existence of unused/unwanted pages
- Unprotected files/directories

## Consequences:

- Attackers could easily gather information about the obsolete/insecure implementations being implemented and craft further attacks.
- They could try and gain access to the default user accounts, unprotected files/directories or try to upload malicious files onto the target machine.

## Mitigations:

-  Implantation of *Suhosin* which helps to patch security flaws in PHP
- Disable the `allow_url_*` in the php.ini file
- Check if sensitive data is present on the client side
- Test for file extension handling
- Test for commonly used urls
- Delete unwanted files/directories
- Remove default accounts
- Test the policies
- Limit access to php config files with .htaccess
- Input sanitisation.

## Tools:
- OPENVAS
- WATOBO
- Wordpress AIO Security Plugin

## Real World Attacks:

<img width="875" alt="Screenshot 2023-06-16 at 16 57 16" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/4516342a-0e27-4a9f-b807-9082936c5d51">
