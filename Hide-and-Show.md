There are several different ways to keep students from seeing valuable educational content. Let us summarize them for you. For each example...

* Some of them can be done in Studio; others need to be done in XML.
* Some of them still leave traces in the Progress page if the hidden material contains assignments, some do not.
* Some of them are checked before XBlock URLs can deliver the content, some are not.

Here we go. Blue headers are links to the official docs.

## [Future Release Dates](https://edx.readthedocs.io/projects/edx-partner-course-staff/en/latest/developing_course/controlling_content_visibility.html#release-dates)

Setting the release date for material in the future.

* Method: **Studio**
* Appears in Progress page? **No**
* XBlock URL is aware? **Yes** - no students can view it, except perhaps beta testers.
<!--
## [Feature-Based Enrollment Visibility](Enrollment-Visibility)

Like cohorted visibility, but specifically for people who have/haven't paid for Verified. Setting this will clear cohorted visibility.

* Method: **Studio**
* Appears in Progress page? **No**
* XBlock URL is aware? **Uncertain** As of this update, we're still in testing.
-->
## [Conditional blocks](Conditional-Blocks)

* Method: **XML**
* Appears in Progress page? **No**
* XBlock URL is aware? **No** - all students can view it.

## [A/B testing](https://edx.readthedocs.io/projects/edx-partner-course-staff/en/latest/course_features/content_experiments/index.html)

Referred to as "Content Experiments" in most documentation.

* Method: **Studio**
* Appears in Progress page? **No**
* XBlock URL is aware? **No** - all students can view it.

## [Cohorted Content](https://edx.readthedocs.io/projects/edx-partner-course-staff/en/latest/course_features/cohorts/index.html)

* Method: **Studio**
* Appears in Progress page? **No**
* XBlock URL is aware? **Yes** - only students in the right cohort will be allowed to view this content via XBlock URL. Note that before the `ficus` release, *no* students were able to see cohorted content via XBlock URL, regardless of their cohort.

## [Content Libraries](https://edx.readthedocs.io/projects/edx-partner-course-staff/en/latest/course_components/libraries.html)

* Method: **Studio**
* Appears in Progress page? **Depends**
* XBlock URL is aware? **No** - all students can view it, and you can draw *any* component from the library, not just the ones that are shown to the student.

## [Subsection Prerequisites](https://edx.readthedocs.io/projects/edx-partner-course-staff/en/latest/developing_course/controlling_content_visibility.html#configuring-prerequisite-course-subsections)

This is for material that *has* a prerequisite, not one that *is* a prereq. Material that *is* a prereq is just normal course material.

* Method: **Studio**
* Appears in Progress page? **Yes**
* XBlock URL is aware? **No**

## [Staff-Only](https://edx.readthedocs.io/projects/edx-partner-course-staff/en/latest/developing_course/course_sections.html#hide-a-section-from-students)

Marking the material as staff-only.

* Method: **Studio**
* Appears in Progress page? **Yes** - note that in releases before `dogwood` (I think) this is a "no", but that turned out to be problematic for courses that wanted to hide exams once they were complete.
* XBlock URL is aware? **Yes** - students will not see this material no matter what.

## Just erase it with javascript

You know, write some little piece of code to hide or remove it once it shows up on the page. Not the most graceful thing in the world.

* Method: **Studio**
* Appears in Progress page? **Yes**
* XBlock URL is aware? **No**

## Hide-from-TOC

With the updates to the edX course outline in Ginkgo, this method no longer works. Items that should be hidden from the Table of Contents on the outline page now appear normally.

If you are running edX release Ficus or earlier, you can create a section that student can access if you link them to it, but which does not appear in the side navigation. Open the appropriate chapter/chapter-name.xml file and add `hide_from_toc="true"` to the chapter tag. This should also work for subsections.

* Method: **XML**
* Appears in Progress page? **Yes**
* XBlock URL is aware? **No** - all students can view it, assuming none of the blocking conditions below are in force.

