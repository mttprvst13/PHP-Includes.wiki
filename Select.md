# Select method

If you do not have your project setup, do so now.

Once you have your project setup the first thing you are probably going to want to do is a select. Lucky for you it is one of the most simple things to do. After you have your include for the main include file(`main.inc.php`) you type something like this:

`$select = $db->select('SELECT * FROM users WHERE \`username\`=\`poopface101\`');`
That will return an array that has numbers as the keys at first. The number has a row that was selected from your query. The value is the actual data, so you could do this:

`echo $select[0]['name];`
That might echo the person's name. So you could make a forum that takes the rows of the topics from your table and do something like this:

    foreach($select as &k => $l){
        echo 'Topic name: ' . $l['name'] . '<br />';
    }
and you might get an output like:

Topic name: Running slow...<br />
Topic name: Bug - Insta kill<br />
Topic name: Update - Fixed website!