From javascript on the page, you can call:

`Logger.log('institution.course.item', JsonObject);`

and whatever you have in the object will be saved in the official edX logs. It could be a single string, or it could be a more complex data structure.

You don't *need* to use the `institution.course.item` format, but you might as well use *some* sort of format, because you'll be digging this out of the edX data dumps and you want to have some way to find it. The JSON object does *not* need to be stringified before it's passed in.

This is used in a lot of Javascript Problem Type examples to log the user's state when they submit the problem. Note that in that case you still need to call the logging code *on the page* and not from within the Javascipt Problem's js code. Calling `parent.Logger.log(.....)` should work fine.

Additional item from Martin Segado:

In case it's helpful, here's a suggestion I sent to MIT's Digital Learning Lab some time back (modified to remove project-specific details):

---

I've been working on a project which requires custom tracking-log events and found the following guidance on event names in the [edX developer guide](http://edx.readthedocs.io/projects/edx-developer-guide/en/latest/analytics.html):

> Event names are intended to be formatted as . separated strings and help processing of related events. The structure is intended to be namespace.object.action. The namespace is intended to be a . separated string that helps identify the source of events and prevent events with similar or identical objects and actions from being confused with one another. The object is intended to be a noun describing the object that was acted on. The action is intended to be a past tense verb describing what happened.
> 
> Examples:
>   * `edx.course.enrollment.activated`
>     * Namespace: `edx`
>     * Object: `course.enrollment`
>     * Action: `activated`

Per that advice, what do folks think of settling on "mitx.dll" as a namespace for DLL experimental/research events, followed by the name of the project/tool? For example, here are the events I'm logging in the latest version of my "supercool" project:
* `mitx.dll.supercool.loaded` - logged when the script is loaded
* `mitx.dll.supercool.error` - logged when the script catches an internal error
* `mitx.dll.supercool.cool_item.transformed` - logged after the script transforms the cool_item

To avoid naming collisions, we could maintain a shared spreadsheet of the different project names in use... that way nobody accidentally names their events mitx.dll.supercool.* for example. I'd be glad to coordinate the effort if people think it's a good idea!
