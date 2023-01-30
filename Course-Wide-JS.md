EdX enabled course-wide javascript and css files sometime in mid-2022. You can find it under Advanced Settings. The format is a python list:

```python
[
  "example.js",
  "https://www.example.com/main.js",
  "etc.js"
]
```

The css setting is done the same way.

In the XML, the values are set on attributes for the <course> tag in the course/whatever.xml file. They look like this:

```html
<course
 other_attributes="whatever"
 course_wide_css="[&quot;example.js&quot;, &quot;https://www.example.com/main.css&quot;]" 
 course_wide_js="[&quot;etc.js&quot;]"
>
```

These work _inside the content iframe_. You can't style the whole page, and you'd end up with a FOUC anyway.