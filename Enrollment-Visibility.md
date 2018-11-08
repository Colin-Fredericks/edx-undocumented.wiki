Feature-Based Enrollment (previously "content gating") restricts unpaid learners from viewing any content that would add to their grade. There's a [Product Description blog post](https://partners.edx.org/resources/feature-based-enrollment-product-description) about this on the Partner Portal.
<!--
This will be settable in Studio with a cog next to the "Edit" button for a problem. If you'd like to set this via XML, change your problem tag as follows:

`<problem other_attributes="whatever">` becomes `<problem other_attributes="whatever" group_access="{&quot;51&quot;: [1, 2]}">`

Yes, those `&quot;` are real and intentional. This is a piece of JSON inside some XML.

What this does is set User Partition 51 (which is the one used for feature-based enrollment) to be able to see material in groups 1 (limited access, audit) and 2 (full access, paid). EdX currently says that these numbers will not change in future implementations.

If you wanted to limit things to just paid, you'd do this instead:

`<problem other_attributes="whatever" group_access="{&quot;51&quot;: [2]}">`

This should also work for non-problem components, though it might only be *obeyed* in graded components (again, still testing). The course-wide default when there's no specific access set is for ungraded or zero-weighted components to be visible to everyone, and for anything that contributes to a user's grade to be visible only to paid users.
-->