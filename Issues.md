## Imported issues 1..522

In the early days, we used JIRA and the Czech language to track the project (*bad* decision in retrospect :sweat_smile:), with the earliest issues not even up to the common standards as we were a team of two and discussed many things face to face.

In October 2015, we decided to move to GitHub and take the project **history** with us, both on the repo level (no "initial commit" with thousands of lines of code) and the issues. The issues were not fun as we needed to write a migration script, fight the GitHub API limitations (e.g., dates cannot be set properly) and eventually translate the issues to English. But there's valuable information in there so we didn't want to throw that part of the project history away.

Still, please consider **issues #1 through #522 "quick and dirty"** – the translation may be poor, the issues may not explain everything in detail, etc.

For newer issues, we try to make them useful and high-quality; they are one of our key artifacts.


## Labels

We use these labels to tag GitHub Issues of VersionPress:


### Issue type

 - `bug` - yes, that
 - `feature` - something new in a release
 - `improvement` - an improvement of an existing feature
 - `task` - e.g. to write a documentation; rarer than the previous types


### Priorities

We generally use overv.io for priorities (cards placed higher have higher priority). `major` and `minor` labels can indicate how "serious" the issue is but we use them quite sparingly.

There is also a yellow `significant` label whose purpose is to highlight issues that are significant enough to be mentioned in the release notes.


### Sizes

overv.io has a nice little feature to estimate how big the issue is (how difficult it is to implement) by using a t-shirt size analogy of L, M, S etc. Sizes are converted to GHI labels like `size:l`, `size:xs` etc.

Sizes are *not* priorities. There might be a high-priority issue that is easy to implement.


### Workflows

Blue-ish labels `in progress` and `in review` correspond to columns in overv.io and indicate the issue state.

The two other columns - new issues and closed issues - are handled by GitHub's native open/closed states.


### Scopes / components

Component labels are prefixed `scope:` so that they are together and further down the alphabet :) We use these:

 - `scope:core` - the core of VersionPress, usually the PHP code of the plugin
 - `scope:gui` - the user interface ("frontend" project since VersionPress v2)
 - `scope:integrations` - integrations with various plugins, themes etc.
 - `scope:sync` - issues touching sync / workflows scenarios, e.g., WP-CLI commands etc.
 - `scope:tests` - automated tests
 - `scope:dev-infrastructure` - things like IDE settings, build scripts etc.
 - `scope:general` - usually coupled with an issue type `task`, such issues usually span more of our systems, not just this repo

We also historically have labels like `scope:website`, `scope:docs`, `scope:blog` etc. but that should now be separate issues in their dedicated repositories.