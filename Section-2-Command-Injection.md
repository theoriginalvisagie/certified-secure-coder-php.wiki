# Intro:

Command injection is also known as *Arbitrary Code Execution*. In this attack we generally inject malicious input that will be passed onto the functions which execute shell commands based on our input.

This occurs when the Web App supplies us with input data such as cookies, forms or header data to the system shell.

## Crafting The Attack:
We can craft the attack like the SQL injection attacks. Shell commands are generally delimited with a semi-colon to allow multiple commands to be chained together.

Below is an example of vulnerable code:
```php
print("Enter name of file to be deleted");

$file = $_GET['file'];

system("rm file");
```

**Request**:
`http://sitename.com/filedelete.php?filanem=file.txt;ls`

The `ls` command we use is used to list all the files in a directory. So by adding this to the end of our url we would expect to get a list of files back when we are prompted to supply a name for a file to be deleted.

**Response**

<img width="847" alt="Screenshot 2023-06-14 at 18 46 34" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/d860b614-e989-49cd-b026-0277eeed4936">

## Function Leading To Command Injection:

- `exec()`
- `passthru()`
- `system()`
- `shell_exec()`
- Backtick Operators

## Mitigations:

We need to make sure that we implement proper input validation. 

PHP also has 2 commands that we could use to sanitise all the inputs before passing it to a command/function:

- `escapeshellarg()`: escapes internal quotes.
- `escapeshellcmd()`: interrupt or override execution by escaping special characters.

**NB**
Consult the php docs to make sure that these commands are not deprecated in newer versions of PHP.

## Prevention:

There are loads of ways to protect agains these attacks. Below is just a simple way of sanitising an input using the `escapeshellcmd` function.

```php
$variable = $_POST['myVar'];
$variable = escapeshellcmd($variable);
```