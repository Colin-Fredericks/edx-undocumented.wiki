Conditional tags allow you to hide or show content based on whether (and how) students have answered particular polls and questions in this course. Maybe even in other courses. Haven't tested that yet.

There is [some documentation for this tag](https://edx.readthedocs.io/projects/edx-partner-course-staff/en/latest/exercises_tools/conditional_module.html), but it's not complete. Here's what you want to do.

Create a vertical (a unit) in Studio or in XML with some content in it. It'll look like this:

```xml
<vertical display_name="Namey Name">
  <html url_name="729d97cf345c4f69b2a68365158fbe7c"/>
</vertical>
```

Then, in the XML, add your conditional tag:

```xml
<vertical display_name="Final Notes">
  <html url_name="729d97cf345c4f69b2a68365158fbe7c"/>
  <conditional url_name="my_first_conditional"/>
</vertical>
```

Then create a "conditional" folder at the root of your course (next to your html and problem folders) and drop my_first_conditional.xml into it. It should look like this:

```xml
<conditional 
    sources="i4x://HarvardX/QMB1/problem/88aa6c33d4ab46139177fb1b56237a2b" 
    message="This space intentionally left blank." 
    correct="True">
  <problem url_name="thing1"/>
  <html url_name="thing2"/>
  <video url_name="thing3"/>
  ...
</conditional>
```

The "sources" attribute is the location of the question or poll you care about. The "message" is shown when people don't see the stuff you hid. The remaining attributes can take on various values:

* correct = "True" or "False", if you want to base this on correctness in a problem.
* attempted = "True" or "False", if you want to base this on whether someone tried a problem.
* poll_answer="some_choice", which should match poll answer IDs in the [old version](https://edx.readthedocs.io/projects/edx-partner-course-staff/en/latest/exercises_tools/poll.html) of the poll tool, and god-knows-what in the [new version](https://edx.readthedocs.io/projects/edx-partner-course-staff/en/latest/exercises_tools/poll_question.html). Maybe the label.

Once you've put your tag and files in place, tar, gzip, and reupload.

You should now be able to turn the conditional material on and off using whatever problem you fed into the "source" attribute.

You *will* see your conditional component in Studio! There's some support for editing them there, but not for creating them ([yet](https://openedx.atlassian.net/browse/TNL-5779)). 

Note that having multiple conditions for one item - say, you need to answer more than one thing correctly in order to get a funny video as a reward - requires you to nest the tags. This can very quickly get ugly. You also can't contain anything but components within the conditional tag, so you can't block off entire sections of the course. I'd love to be proven wrong on this.