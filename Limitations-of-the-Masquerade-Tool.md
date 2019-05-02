The dropdown at the top of the page that you see as a staff user is called the ***Learner Masquerade Tool***. It lets you switch between Audit and Verified, switch between various Cohorts, see things as a particular learner would, and so forth. Those divisions are all called ***user partitions***. Cohorts are one type of partition; A/B experiment groups are another.

The Masquerade Tool works properly in the following use cases:
* When you are viewing things as Staff, you'll see everything.
* When you are viewing things as a particular user, you'll see things as that user should see them.
* When you have **only divided your course via one type of partition**, you can use the tool to switch between different partitions within that type. For instance, if your course has feature-based enrollment (and not cohorts or A/B testing or etc.), then you can switch into Full-Access Users or Limited-Access Users and have confidence that you are seeing the right thing.

The Masquerade Tool becomes unreliable when you have ***more than one type of partition.***

Part of this is because it is not known what the default is for one partition type when you're viewing things for another. For instance, if your course has cohorts, A/B testing, and feature-based enrollment, and you set the Masquerade Tool to "Limited-Access Users", that sets your view to align with the feature-based enrollment partition. However, which cohorted content you see is unspecified.