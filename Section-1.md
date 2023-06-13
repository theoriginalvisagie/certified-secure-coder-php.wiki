# Blind SQL Injection:

Blind SQL injection is a type of injection vulnerability in which the web application will be vulnerable to SQL injection but results of injection won't be displayed.

## Boolean Based Injection:

By sending `true` or `false` queries to the server an attacker is able to compromise the entire database. By comparing the response to the `true` query with the response of the `false` query, an attacker can do blind SQL injection.

Below is an example of a url that get's user info
```
192.168.56.1/btslab/vulnerability/sqli/UserInfo/php?id=1
```

What happens when we add an apostrphe after the *ID* value?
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
