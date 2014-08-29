### Stand-alone apps we'll likely need:

#### Signup

Allows users / contributors of the CI to create an account.  Needs some method to ensure that the accounts correspond to people who really are faculty.  Perhaps new account creators must submit their email address and faculty home page and are given no permissions until the CI admins can vet it?

#### Auth

When users attempt to access the site, they should be limited in what they can see / do by their account credentials.  At the very least, we need three categories: 

1. CI contributors (Can see and edit the CI and development information.)
2. CI users (Can see the CI and deploy it to a group of students.)
3. Everyone else (Can't do much of anything.  Accounts in this state until we can verify they're faculty?)

See [[Development Ben]] for a full explanation of user types and privileges.

#### Voting

As we choose concepts, create questions, etc., we'll need some mechanism for differentiating content quality.  CI contributors voting seems like a natural way to do choose among multiple options.  Might also include a mechanism for requiring votes for consensus (e.g., every contributor must agree before moving on to the next development stage). We also might want to investigate adding a Delphi Process (perhaps making it a standalone app). At least 4 CIs have used it to poll experts on relevant concepts, and it seems to be the preferred method of conducting that.

#### Commenting

As we choose concepts, create questions, etc., we'll need some mechanism for CI contributors to discuss **why** they think content is/isn't acceptable. Comments will be threaded, and there will most probably be a single page (consistent for anything that can be commented on) for people to discuss. Think of it as the commenting page on Reddit.

#### Versioning

As a piece of content changes, we don't want to simply overwrite its previous versions.  Instead, we should keep them around, in case we ever want to revert to (or just view) past version.

[Reversion](https://github.com/etianen/django-reversion) Seems like a good candidate that's up to date and [easily available](http://packages.ubuntu.com/trusty/python-django-reversion).

#### Email / Direct contact

CI development will periodically require us to solicit responses from students, experts, etc.  We need a mechanism for emailing questions and recording responses.  This will also be useful when the CI is finished, for deploying the CI to classes.

#### Exam / survey

We need to model and manipulate exams that consist of one or more questions.  This could be used to represent CIs and probably also for surveys.

### CI-specific / Core CI apps:

#### Classification and topic establishment (stage 1)

Provides the necessary tools for CI contributors to indicate important topics, concepts, and questions.  Should allow them to vote/discuss their selections and ultimately classify them into modules.

Stage 1 aims to build a tree-like data structure that represents topic/concept/question hierarchy via an iterative, democratic voting and filtering process for each node. Each contributor starts by proposing their initial ideas. The ideas are consolidated into a large list and pruned by an administrator. Each contributor is then asked to rank the list, and an optimal choice is determined. This process continues recursively until a "master tree" is built.

Contributors vote on whether or not they approve of the whole tree structure. Anyone can propose changes to the tree that can be voted on. If a change is voted through successfully, the master tree updates and everyone is given an option to change their votes. This continues iteratively until the tree has enough satisfactory votes.

More information can be found [here](https://github.com/kevincwebb/conceptum/wiki/Detailed-Overview-of-Stage-1).

#### Interviews identifying expert vs. novice thinking (stages 2-3)

Allows contributors/interviewers to record their data/metadata and uses direct contact to survey students to collect survey responses regarding their understanding / interpretation of concepts.

#### CI creation/validation/analysis (stages 4-6)

Provides tools for creating and editing a CI, manipulating validation information, and analyzing CI results.  This marks the steady-state behavior of the platform, since steps 4-6 are iterative.

### Other important functionality:

#### User interface

We need templates that deliver and organize CI development processes in a clear and usable way.