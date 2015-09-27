# Starting

1. To start off, your going to want to create a folder in the directory of your code named 'includes'.
2. Next you want to copy the files from this repository to that includes folder.
3. After that you are going to want to edit your ini.inc.php file so its something like this:

    <?php
    // host
    $host = ($_SERVER['HTTP_HOST'] == 'localhost' ? 'localhost' : 'coolhosting.net'); // The host for your databse
    $host2 = ($_SERVER['HTTP_HOST'] == 'localhost' ? '/home/me/www/folder/ : '/home/user14223/www/htdocs/'); /The folder on your webserver
    $wsite = 'MW'; // Your website(used in errors)
    $wsitename = 'MyWebsite'; // The name of your website
    // database
    $dbuser = 'jeff'; // Your database username
    $dbname = 'myDatabase'; // Your database name
    $dbpass = 'password12345'; // Your user password
    // brute force login protection
    $ini['bftime'] = 600; 	// seconds to wait until allowed to login again
    $ini['bfattempts'] = 5;	// # of login attempts before blocked
    ?>
4. Once that is done your going to want to go into your index file and do:
`include 'includes/main.inc.php';`
5. Your done setting up! it was that simple! Now go and simply do database stuff!