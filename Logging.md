From javascript on the page, you can call:

`Logger.log('institution.course.item', JsonObject);`

and whatever you have in the object will be saved in the official edX logs. It could be a single string, or it could be a more complex data structure.

You don't *need* to use the `institution.course.item` format, but you might as well use *some* sort of format, because you'll be digging this out of the edX data dumps and you want to have some way to find it. The JSON object does *not* need to be stringified before it's passed in.

This is used in a lot of Javascript Problem Type examples to log the user's state when they submit the problem. Note that in that case you still need to call the logging code *on the page* and not from within the Javascipt Problem's js code. Calling `parent.Logger.log(.....)` should work fine.