Welcome to the jstest wiki!
<br>

This library is free to use and represent a good way to standardise the test protocole.
<br><br>
Example of using: <br>
```javascript
var test = new jsTest();
test.launchTest(
    {
        test1 : function() {
            console.log("hello world");
        },
        test2 : function() {
            test.$.get('url.html');
            // ......
        }
        // .....
    }
);
```

