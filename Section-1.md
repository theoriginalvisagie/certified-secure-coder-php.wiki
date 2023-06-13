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

