### Stand-alone apps we'll likely need:

#### Signup

Allows users / contributors of the CI to create an account.  Needs some method to ensure that the accounts correspond to people who really are faculty.  Perhaps new account creators must submit their email address and faculty home page and are given no permissions until the CI admins can vet it?

#### Auth

When users attempt to access the site, they should be limited in what they can see / do by their account credentials.  At the very least, we need three categories: 

1. CI contributors (Can see and edit the CI and development information.)
2. CI users (Can see the CI and deploy it to a group of students.)
3. Everyone else (Can't do much of anything.  Accounts in this state until we can verify they're faculty?)

#### Voting

As we choose concepts, create questions, etc., we'll need some mechanism for differentiating content quality.  CI contributors voting seems like a natural way to do choose among multiple options.  Might also include a mechanism for requiring votes for consensus (e.g., every contributor must agree before moving on to the next development stage). We also might want to investigate adding a Delphi Process (perhaps making it a standalone app). At least 4 CIs have used it to poll experts on relevant concepts, and it seems to be the preferred method of conducting that.

#### Commenting

As we choose concepts, create questions, etc., we'll need some mechanism for CI contributors to discuss **why** they think content is/isn't acceptable.

#### Versioning

As a piece of content changes, we don't want to simply overwrite its previous versions.  Instead, we should keep them around, in case we ever want to revert to (or just view) past version.

#### Email / Direct contact

CI development will periodically require us to solicit responses from students, experts, etc.  We need a mechanism for emailing questions and recording responses.  This will also be useful when the CI is finished, for deploying the CI to classes.

### CI Core?
classification

### Other important functionality:

#### User interface

We need templates that deliver and organize CI development processes in a clear and usable way.