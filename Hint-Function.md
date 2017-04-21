The hint function does more than generate hints. You can see the simplest things it does at the official docs for [Problem with Adaptive Hint](https://edx.readthedocs.io/projects/edx-partner-course-staff/en/latest/exercises_tools/problem_with_hint.html), but it does far more.

What the hint function actually does is to change the `correct_map` for a problem after it has been submitted, but before it gets to the students.

What's in the `correct_map`? A lot. For full details see [edx-platform/common/lib/capa/capa/correctmap.py](https://github.com/edx/edx-platform/blob/master/common/lib/capa/capa/correctmap.py), but some of the more useful bits are:

* `correct_map.set_property()` where you pass it answer_id, property, and value. It's the all-purpose setter. As an example, `correct_map.set_property(aid, correctness, True)`. The answer ID in multi-part problems can be tricky; I'd like to write more about that later.
* `correct_map.set_overall_message(message_str)` sets a message that applies to the question as a whole, rather than to individual inputs.
* and the hint-setting functions you see in the official docs.