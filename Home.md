Welcome to the jstest wiki!
<br>

This library is free to use and represent a good way to standardise the test protocole.
<br><br>
Example of using: <br>
```javascript
var test = new JsTest();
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

***
#Documentation
## prototype JsTest(_int_ timer = 500)
_int_ timer: time out between each test (in millisecond).<br>

###public void launchTest(_object_ testList)

_object_ testList: list of all test you need to launch.

###public object $

The jQuery 3.1.1 instance of the JsTest

