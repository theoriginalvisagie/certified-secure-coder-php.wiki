# Intro:

Object injection allows us to perform a variety of other attacks such as *Application Denial of Service*, *SQL Injection*, *Code Injection*. This vulnerability becomes apparent when the inputs are not properly sanitized before passing it to the `unserialize()` method.

PHP contains object serialization that could be exploited by attackers to pass serialized strings to a vulnerable `unserialze()` call.

## Attack:

We can only use this exploit if the following conditions are met:
- The app has a class that implements *magic methods* such as `__construct()` or `__destruct()`.
- Classes that are used during the attack should be declared while calling the `unserialize()` method.
- If the previous is not met then the object autoloading must be supported for those classes.

## Consequences:

- We could deface the website
- We could send spam mails using the website
- We could obtain the database credentials
- We could get access to confidential information.

## Mitigation:

- Use `JSON` instead of `unserialize()`
- Input validation
- Source code analysis must be performed at the implementation phase of the secure SDLC.