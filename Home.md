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
## prototype JsTest(_bool_ jQuery = true)
_bool_ jQuery, set false to disable the usage of distant jQuery. Usefull with no internet connection<br>

###public int getTimer()

Return the current timer.

###public void launchTest(_object_ testList)

_object_ testList: list of all test you need to launch.

###public void setTimer(_int_ timer)

_int_ set different timer in milliseconds (default 500) between each test.

###public object $

The jQuery 3.1.1 instance of the JsTest, if jQuery parameter is set to false in the constructor, the object is empty.

