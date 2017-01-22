Welcome to the jstest wiki!
<br>

This library is free to use and represent a good way to standardise the test protocole.
<br><br>
Example of using: <br>
`
var test = new jsTest();<br>
test.launchTest(<br>
    {<br>
        test1 : function() {<br>
            console.log("hello world");<br>
        },<br>
        test2 : function() {<br>
            test.$.get('url.html');<br>
            // ......<br>
        }<br>
        // .....<br>
    }<br>
);<br>
`

