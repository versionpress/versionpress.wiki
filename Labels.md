We use these labels to tag GitHub Issues of VersionPress:

## Issue type

 - `bug`
 - `feature` - something new in a release
 - `improvement` - an improvement of an existing feature
 - `task` - e.g. to write a documentation; rarer than the previous types


## Priorities

We generally use overv.io for priorities (cards placed higher have higher priority). `major` and `minor` labels can indicate how "serious" the issue is but we use them quite sparingly.

There is also a yellow `significant` label whose purpose is to highlight issues that are significant enough to be mentioned in the release notes.


## Workflows

Blue-ish labels `in progress` and `in review` correspond to columns in overv.io and indicate the issue state.

The two other columns - new issues and closed issues - are handled by GitHub's native open/closed states.


## Scopes / components

Component labels are prefixed `scope:` so that they are together and further down the alphabet :) We use these:

 - `scope:core` - the core of VersionPress, usually the PHP code of the plugin
 - `scope:gui` - the user interface ("frontend" project since VersionPress v2)
 - `scope:integrations` - integrations with various plugins, themes etc.
 - `scope:sync` - issues touching sync / workflows scenarios, e.g., WP-CLI commands etc.
 - `scope:tests` - automated tests
 - `scope:dev-infrastructure` - things like IDE settings, build scripts etc.
 - `scope:general` - usually coupled with an issue type `task`, such issues usually span more of our systems, not just this repo

We also historically have labels like `scope:website`, `scope:docs`, `scope:blog` etc. but that should now be separate issues in their dedicated repositories.