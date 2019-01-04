Once you have installed the Korabox on your server, you can also customize the source code on your own wishes. You also have the ability to create even new actions and connect new devices. 

All you need to know is, that you can use the function `jks_korabox` in the DEV console of Jeddsan Kora, in order to trigger functions on the Korabox server. Here is an example of how to use it:

```php
$data = jks_string_json_d(jks_korabox("mystrom/on.php?name=$name", $_JKS["token"]), true);
```
You call there the myStrom on function to simply turn on a device which has the name provided over GET. Also you have to pass the token of the user for authentication. You will get as a return the output of the file. In this example it is a JSON output which can detect, if the action was successful or not.

Now to create your own action you simply can create in the root folder `jeddsan` the files which you want to access with Kora. Best practice could be to create like the `mystrom` and `hue` folder your own folder to identify your own created actions.

### Template for your own action
To protect your actions, you can use the following example to require an authentication.
```php
<?php
if (!isset($_SERVER['PHP_AUTH_USER'])||!isset($_SERVER['PHP_AUTH_PW'])) {
    header('WWW-Authenticate: Basic realm="Korabox"');
    header('HTTP/1.0 401 Unauthorized');
    $json = array("status"=>false,"message"=>"unauthorized");
}else{
  require "../../include/connection.php";
  /*
  May import some libraries here
  */
  require "../Token.php";
  $token = new Token($_SERVER['PHP_AUTH_PW']."",$con);
  if($token->isValid()){
    /*
    Your custom action
    */
  }else{
    $json = array("status"=>false,"message"=>"wrongtoken");
  }
}
echo json_encode($json);
?>
```