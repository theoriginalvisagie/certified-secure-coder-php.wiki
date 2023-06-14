# Intro:

XML Injection is an attack that is used to compromise the logic of an XML application. This attack can be used to insert malicious content into the resulting document.

XML Injections are possible in these different vectors of XML:
- In sections of the CDATA
- In the attributes of Nodes
- In the Node values

## CDATA:

CDATA sections are used to escape the blocks of text that contain which are recognised as markup. That is why these characters are enclosed in a CDATA section that is not passed by an XML parser.

## Attacking:

<img width="847" alt="Screenshot 2023-06-14 at 19 11 07" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/87a2e1ef-201f-422a-af07-3e094eade4c6">

# XPath Injectoion:

XPath is a language that has been designed to operate on data described with XML. The injection allows us to inject XPath elements into the queries. This is used to bypass authentication or access information in an unauthorised manner.

<img width="847" alt="Screenshot 2023-06-14 at 19 14 05" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/651c88ee-31cc-4e44-bca1-2d811a1ec931">

<img width="862" alt="Screenshot 2023-06-14 at 19 14 19" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/2839e389-3cac-40bd-b64b-4b2558e7ccce">

## Mitigations:

Input validation and sanitisation should be implemented before the input data reaches the main program code. Disabling the resolution of custom entities in XML to local files and remote `HTTP` requests by using `libxml_disable_entity_loader(true)` 

In addition to the existing input validation, implementing a more sophisticated approach that escapes/encodes characters that can be interpreted as XML is a better option.

We can also use functions to filter out any unwanted characters from our inputs i.e. `str_replace()` or `preg_match()`.

**NB**
Consult the PHP docs to find the latest ways of escaping strings to avoid using deprecated functions.