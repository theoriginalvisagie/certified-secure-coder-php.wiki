# Blind SQL Injection:

Blind SQL injection is a type of injection vulnerability in which the web application will be vulnerable to SQL injection but results of injection won't be displayed.

## Boolean Based Injection:

By sending `true` or `false` queries to the server an attacker is able to compromise the entire database. By comparing the response to the `true` query with the response of the `false` query, an attacker can do blind SQL injection.

Below is an example of a url that get's user info
```
192.168.56.1/btslab/vulnerability/sqli/UserInfo/php?id=1
```

What happens when we add an apostrophe after the *ID* value?
```
192.168.56.1/btslab/vulnerability/sqli/UserInfo/php?id=1'
```

It would display a custome error stating that no data has been found.

In the database server perspective, nothing changes. However the error message produced from the DB server will be suppressed in the Application Level i.e. the code such as below:
```php
$id=$_GET['id'];
$result = mysql_query("SELECT * FROM users WHERE id=".$id");
$data = @mysl_fetch_array($result);

if($data){
  echo "About {$data['username']}: <br>{$data['about']}";
}else{
  "Oops, No data found."
}
```

To test this SQL Injection we can follow the following flow chart:

```mermaid
graph TD;

start-->markdown["url: example.com/info?id=33"]
markdown-->markdown2["Change DI value to *33 and 1=1*"]
markdown2-->c["Does the page load normally?"]
c-->|Yes| d["Change ID value to 33 and 1=2"]
c--> |No| e["Try Alternative Techniques"]
d-->|Yes| f["Does the page load normally?"]
f--> |Yes| g["Might be vulnerable"]
f-->|No| h["Might not be vulnerable"]
```

## Exploitation:

```mermaid
graph TD;

start-->markdown["url: example.com/info?id=33"]
markdown-->markdown2["Change ID value to 33 and substring(version(),1,1)=4"]
markdown2-->c["Does the page load normally?"]
c-->|Yes| d["DB Version is 4.x"]
c--> |No| e["Change ID value to 33 and substring(version(),1,1)=5"]
e--> f["Does the page load normally?"]
f--> |Yes| g["DB Version is 5.x"]
```

## Determining The Length of DB Name:

```mermaid
graph TD;

start-->markdown["url: example.com/info?id=33"]
markdown-->markdown2["X=1"]
markdown2-->c["Change ID value to 33 and character_length(database())=X"]
c-->d["Unknown column error?"]
d-->|Yes| e["Length of DB name is X"]
d--> |No| f["x=x+1"]
f--> c
```

![image](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/a0e97426-ba32-4787-929c-bac9369f69a9)

## Determining Characters in BD Name:

By inserting `and substring(database(),1,1)='a'` into the url after the parameter, if the page loads normally we can assume that the first char in the DB name is "a". To determine the next character we simply change the `,1,1)='a'` to `,2,1)='a'` and so on and so forth. 

![image](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/4fc04924-232c-46a9-b1a4-c58070fefc70)

From all the previous injection attacks we can determine the following:
- The length of the DB name
- Each subsequent character in the DB name

By utilizing this way we can gather information from the DB server and a successful exploitation allows an attacker to dump an entire DB.

# SQL Injection:

SQL injection is one of the most dangerous vulnerabilities in which user supplied data is being directly passed to SQL queries without any validation. It enable attackers to execute arbitrary SQL queries. One can also bypass login with this method.

The below is a basic layout of how web applications work: 
![image](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/75762367-9c39-4cbd-8b10-f213cd9dc9bf)

In simple terms:

![image](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/427dd265-69f9-4f46-baff-f012a040331a)

Flow of information:
![image](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/5e8170ca-1481-442b-91c4-1b8f0ecc8b83)

Having a basic login page where a user inputs their username and password, we can expect the code to look something as follows:
```php
$username = $_POST['username'];
$password = $_POST['password'];

$sql = "SELECT * FROM users WHERE username='$username' AND password='$password'";

$result = mysql_query($sql) or die(mysql_error());

if(mysql_num_rows($result) == 1){
  echo "Success";
}else{
  echo "Fail";
}
```

What happens if we enter a username with the apostrophe character:

![image](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/43458c51-b9bd-41d8-895c-620ee9f581a2)

If we have a look at what the SQL statement would look like in the DB:
```sql
SELECT * FROM users WHERE username='david'' AND password = 'pass';
```

## Explotation:

The extra apostrophe gives us an opportunity to exploit the SQL statement by appending a `DROP1 statement to the username as follows:

![image](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/3d054917-8c07-4c8b-bea8-b73175c4fb73)

From the perspective of the BD it would look as follows:

![image](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/a3eac8a4-fc9c-4024-b145-77e7bb9812b5)

## Login Bypass:

By adding the following into the username field on a form we can bypass the login validation and login as an admin on a system:
```
admin' or '1'='1';#
```

From the DB perspective this is what is happening:

![image](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/0055d329-174d-46f1-aee5-589e696c9f0c)

# Time Based SQL Injections:

In certain instances the application won't make any difference in the page even if it is vulnerable to SQL injections, so the tester won't be able to determine whether the injection was successful or not. When this happens we can use what is called the Time Based SQL injection attacks.

We determine if the injected query has succeeded by having the DB server pause for some time. If the query was successful then the response we get back from the server will be delayed.

```mermaid
graph TD;

start-->a["url: example.com/info?id=1"]
a-->b["Send request and note down the response time."]
b-->c["Change ID value to 1-sleep(4)"]
c-->d["Does the page load slower then normal?"]
d-->|Yes| e["Might be vulnerable"]
d--> |No| f["Try other techniques"]
```

## MySQL Functions to Use:

![image](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/f55578c3-616d-408f-a9ea-5260c53306fa)

![image](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/0f5448a0-b964-43a5-a9cf-1a1d334145ba)

## Exploitation:

Just like **Boolean based SQL Injection**, we are going to ask the database a series of true or false questions, however, the difference will be identified based on the response time.

```mermaid
graph TD;

start-->a["url: example.com/info?id=1"]
a-->b["Change ID value to 1-IF(MID(version(,1,1)='5'),sleep(10),0)"]
b-->c["Does the page load slower then normal?"]
c-->|Yes| d["DB Version is 5.x"]
c-->|No| e["Change ID value to 1-IF(MID(version(,1,1)='4', BENCHMARK(10000000, ENCODE('CSPF','CSPF')),0)"]
e-->f["Does the page load slower then normal?"]
f-->|Yes| g["The DB version is 4.x"]
```

![image](https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/52ca3164-d246-4f03-b7f1-cf73b4d2fe00)

# Union Exploitation:

With the help of `UNION` operator and the `ORDER BY` clause, we are able to dump the entire database from the web application. 

We use `UNION` to combine multiple select statements into a single result set. 

Some rules that need to be followed:
- The number of columns should be the same in all `SELECT` statements.
- The columns should have the same data types.

ex:
```sql
SELECT id, name FROM users UNION SELECT id, name FROM moderators
```

## Information Schema:

The schema stores all the information related to the database. It also stores the information of all other databases on the same server.

<img width="808" alt="Screenshot 2023-06-13 at 20 24 43" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/a4f120e3-5078-415a-8e7d-66dc057b1156">

```sql
SELECT * FROM information_schema.tables
```

<img width="808" alt="Screenshot 2023-06-13 at 20 26 06" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/fe30e40d-5b23-4f66-827f-0d47cc359fd0">

```sql
SELECT column_name FROM information_schema.columns WHERE table_name='users'
```

## Exploitation:

- `UNION` only works if the number of columns are equal
- We need to find the number of columns that are currently selected
- We can use `ORDER BY` to achieve this

```mermaid
graph TD;

start-->a["url: example.com/info?id=2"]
a-->b["X=1"]
b-->c["Change ID value to 2 ORDER BY X"]
c-->d["Unknown column error message?"]
d-->|Yes| e["Number of columns is X-1"]
d--> |No| f["X=X+1"]
f-->c
```

<img width="808" alt="Screenshot 2023-06-13 at 20 33 14" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/b26d3fc9-3702-493c-9b65-78b3ba19942b">

<img width="808" alt="Screenshot 2023-06-13 at 20 34 40" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/b990c963-6213-4a69-9333-544145d4bb99">

<img width="808" alt="Screenshot 2023-06-13 at 20 34 59" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/67804b7a-4e97-4932-a228-1eed24cceeca">

<img width="808" alt="Screenshot 2023-06-13 at 20 35 16" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/5b477f6c-5815-4a46-ba23-2b2e3843d4a6">

<img width="808" alt="Screenshot 2023-06-13 at 20 35 24" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/599bb485-efda-4037-9008-94663118d3c0">

<img width="825" alt="Screenshot 2023-06-13 at 20 35 40" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/f4cb3a11-323e-4b07-ae3d-7ad2764bf5c6">

<img width="847" alt="Screenshot 2023-06-13 at 20 36 05" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/5376085c-f2ba-4b19-ad4a-992560c3a01a">

<img width="847" alt="Screenshot 2023-06-13 at 20 36 28" src="https://github.com/theoriginalvisagie/certified-secure-coder-php/assets/67701001/4ab1c0bd-29b1-4394-8b3c-f7420a8ad6ff">

# Preventing SQL Injection:

We can prevent SQL injections by doing the following:
- Do input validation
- Use prepared statements
- Least Privilege

## Input Validation:

We need to make sure:
- All input is validated and sanitised
- Check that for any given input it has a expected data type i.e. `is_numeric()`
- If the input is an integer, use `intval` to convert to a number
- If the DB does not support parameterised input, we can use `mysqli_real_escape_string().

## Prepared Statements:
Prepared statements are the most recommended defence against SQL injection.

We separate the SQL logic and the Data:
- **Prepare**: The DB server passes the given query and allocates space for the parameters.
- **Binding** Once the statement is prepared we can pass the parameters. What ever is passed into the parameters is considered as data **ONLY** and prevents injections.

ex:
```php
$sql = "UDPATE users SET username=? WHERE id=?";
$stmt = $db->prepare($sql);

$id = $_GET['id'];
$name = $_GET['name'];
$stmt->bindParam(1,$name);
$stmt->bindParam(2,$id);
```

## Least Privilege:
- Minimise the privilege assigned to every DB account.
- Never give root access to DB accounts