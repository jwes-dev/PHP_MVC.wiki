Unzip the download into the directory where you want to deploy into.
To run your PHP application you need a remote PHP host or a local php host like XAMPP. You can download XAMPP from [here](https://www.apachefriends.org/download.html)

### Set the paths
You will find two variables in the global.php names APP_ROOT and FILES_ROOT
Let's say you want to deploy into C:/xampp/htdocs/MyApp

your variables should then be set like this

`
define("APP_ROOT", "/MyApp");
define("FILES_ROOT", $_SERVER["DOCUMENT_ROOT"]."/MyApp");
`
### Linking your database
Just below the APP_ROOT and FILES_ROOT you will find a bunch of define statements.
Manuplate them to initialise your database connection

