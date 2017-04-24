There are several different ways to keep students from seeing valuable educational content. Let us summarize them for you. For each example...

* Some of them can be done in Studio; others need to be done in XML.
* Some of them still leave traces in the Progress page if the hidden material contains assignments, some do not.
* Some of them are checked before XBlock URLs can deliver the content, some are not.

Here we go:

## Hide-from-TOC

To have a section that student can access if you link them to it, but which does not appear in the navigation, open the appropriate chapter/chapter-name.xml file and add `hide_from_toc="true"` to the chapter tag. This should also work for subsections.

* Method: **XML**
* Appears in Progress page? **Yes**
* XBlock URL is aware? **No** - all students can view it, assuming none of the blocking conditions below are in force.

## Future Release Dates

Setting the release date for material in the future.

* Method: **Studio**
* Appears in Progress page? **No**
* XBlock URL is aware? **Yes** - no students can view it, except perhaps beta testers.

## Conditional blocks

* Method: **XML**
* Appears in Progress page? **No**
* XBlock URL is aware? **No** - all students can view it.

## A/B testing

Referred to as "Content Experiments" in most documentation.

* Method: **Studio**
* Appears in Progress page? **No**
* XBlock URL is aware? **No** - all students can view it.

## Cohorted Content

* Method: **Studio**
* Appears in Progress page? **No**
* XBlock URL is aware? **Yes** - only students in the right cohort will be allowed to view this content via XBlock URL. Note that before the `ficus` release, *no* students were able to see cohorted content via XBlock URL, regardless of their cohort.

## Subsection Prerequisites

This is for material that *has* a prerequisite, not one that *is* a prereq. Material that *is* a prereq is just normal course material.

* Method: **Studio**
* Appears in Progress page? **Yes**
* XBlock URL is aware? **No**

## Staff-Only

Marking the material as staff-only.

* Method: **Studio**
* Appears in Progress page? **Yes** - note that in releases before `dogwood` (I think) this is a "no", but that turned out to be problematic for courses that wanted to hide exams once they were complete.
* XBlock URL is aware? **Yes** - students will not see this material no matter what.

## Just erase it with javascript

You know, write some little piece of code to hide or remove it once it shows up on the page. Not the most graceful thing in the world.

* Method: **Studio**
* Appears in Progress page? **Yes**
* XBlock URL is aware? **No**
