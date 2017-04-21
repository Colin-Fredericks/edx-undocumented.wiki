You can create a python library to, for example, store custom grading functions that you use often.

Take your library folder, zip it up (regular zip, not tar.gzip), and name it `python_lib.zip`. Drop it (still zipped) into Files & Uploads.

At the top of your grading script, `import python_lib` or `from python_lib import whatevs` and proceed normally from there.

You can see an example of this at [hx-py](https://github.com/Colin-Fredericks/hx-py), where we've got some code that supports our custom javascript problems.