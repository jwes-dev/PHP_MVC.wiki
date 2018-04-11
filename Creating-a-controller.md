## Why do you need a controller?

A controller gives meaning to a resource path. The controller takes care of the logical part of the request.

Creating a controller means to create a resource. The resource can be a raw data or a view page.

### Adding a controller to your app

Add a new file to the controllers page and name it as <controller_name>Controller.php. Then create a class like below

`
class HomeController
{
    public function Index()
    {
        $this->View();
    }
}
`

Once your controller is ready you can choose to either deliver the raw data or through a normal html page.

### HTML Page
In the Views folder create a sub folder and name it as <controller_name>(In our example 'Home'). Then create a file names Index.php in this folder.
Copy paste the below code in the index.php


`
<?php
    $Context->Title = "Home";
    function RenderBody(){
?>
<h2>Index.</h2>
<!--Write your html/php script here-->
<?php
    }
?>
`

Your first Action is ready. Now you can call the action by using the path <controler_name>/<action_name>. In this case Home/Index
