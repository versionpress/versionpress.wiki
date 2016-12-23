On this page:

- [Labels](#labels)
- [About the imported issues 1..522](#imported-issues-1522)

## Labels

We use these labels to tag GitHub Issues of VersionPress:


### Issue type

 - [![image](https://cloud.githubusercontent.com/assets/101152/14350269/b015a524-fcc8-11e5-8ea5-3b89533af931.png)](https://github.com/versionpress/versionpress/labels/bug) – yes, that. If it's a major bug, it is marked as [![image](https://cloud.githubusercontent.com/assets/101152/14350846/00893d4c-fccc-11e5-82d0-a2c79194c59a.png)](https://github.com/versionpress/versionpress/issues?utf8=%E2%9C%93&q=label%3Abug+label%3Amajor+).
 - [![image](https://cloud.githubusercontent.com/assets/101152/14350871/43f00b88-fccc-11e5-9b22-5eaa5cc90840.png)](https://github.com/versionpress/versionpress/labels/feature) – something new in a release.
 - [![image](https://cloud.githubusercontent.com/assets/101152/14350903/74ac9278-fccc-11e5-81e7-5d67804b0ae1.png)](https://github.com/versionpress/versionpress/labels/improvement) – an improvement of an existing feature.
 - [![image](https://cloud.githubusercontent.com/assets/101152/14350935/a0a92ed6-fccc-11e5-85ff-0d7225ad4fa2.png)](https://github.com/versionpress/versionpress/labels/task)
 – e.g. to write a documentation; rarer than the previous types.


### Importance

We generally use **[overv.io](https://overv.io/versionpress/versionpress/) for priorities** (cards placed higher have higher priority) but there are also a couple of labels related to this:

- [![image](https://cloud.githubusercontent.com/assets/101152/14351091/ad76eefe-fccd-11e5-8f69-9a43c334c525.png)](https://github.com/versionpress/versionpress/labels/minor) marks relatively unimportant issues.
- [![image](https://cloud.githubusercontent.com/assets/101152/14351126/d90c2386-fccd-11e5-9335-cba428991795.png)](https://github.com/versionpress/versionpress/labels/major) is only used with bugs, forming the "major bug" pseudo-label.
- [![image](https://cloud.githubusercontent.com/assets/101152/14351205/4947925c-fcce-11e5-8ec7-436839e9e007.png)](https://github.com/versionpress/versionpress/labels/significant) is used by other issue types to highlight issues that are worth mentioning in the release notes or are otherwise significant.


### Issue states

Blue-ish labels mark various issue states. We use four issue states that are best visualized on the [overv.io board](https://overv.io/versionpress/versionpress/):

1. **Open issues** don't have any label, they are just ![image](https://cloud.githubusercontent.com/assets/101152/14431557/7a5e3aa4-0006-11e6-9351-1fb26c036e50.png) on GitHub. Nobody is working on them currently. [![image](https://cloud.githubusercontent.com/assets/101152/14431477/2fc9724c-0006-11e6-91ac-4dbf763c97b8.png)](https://github.com/versionpress/versionpress/labels/discussion) label can be used when a decision decision needs to be made before coding starts.
2. [![image](https://cloud.githubusercontent.com/assets/101152/14351402/5f382f30-fccf-11e5-8ae9-9ff772cb3658.png)](https://github.com/versionpress/versionpress/labels/in%20progress) marks issues that are being worked on.
3. [![image](https://cloud.githubusercontent.com/assets/101152/14351428/81e72f90-fccf-11e5-807a-4944ee0631c9.png)](https://github.com/versionpress/versionpress/labels/in%20review) marks issues that are considered done by the assignee and are undergoing a review.
4. **Closed issues** again have no label, they just use the ![image](https://cloud.githubusercontent.com/assets/101152/14431610/b0c9c2b6-0006-11e6-902e-85db13f9880f.png) GitHub state. There are special labels marking the closed issues:
    - [![image](https://cloud.githubusercontent.com/assets/101152/14431340/7b729ada-0005-11e6-9a88-569bc35b89b8.png)](https://github.com/versionpress/versionpress/labels/won't%20fix)


### Scopes (components)

Areas of work (scopes, components) are prefixed `scope:`. We use these:

 - [![image](https://cloud.githubusercontent.com/assets/101152/14351450/ae56a7c2-fccf-11e5-99e0-6e11f56d2f5e.png)](https://github.com/versionpress/versionpress/labels/scope%3Acore)
 The core versioning functionality. Technically, most of the PHP code of the plugin falls into this category, just the workflow features (cloning, merging etc.) are marked with the `scope:workflows` label.
 - [![image](https://cloud.githubusercontent.com/assets/101152/14421669/302145cc-ffd3-11e5-8d7a-df73c3cc5a9b.png)](https://github.com/versionpress/versionpress/labels/scope%3Agui) UI things, i.e., what users click on. The "frontend" project since VersionPress 2.0.
 - [![image](https://cloud.githubusercontent.com/assets/101152/14430961/d790d5ae-0003-11e6-83e2-9b466fb73d7f.png)](https://github.com/versionpress/versionpress/labels/scope%3Aintegrations) Integrations with 3<sup>rd</sup> party plugins, themes, hosts etc.
 - [![image](https://cloud.githubusercontent.com/assets/101152/14431018/0cb33632-0004-11e6-8a52-9114acb32af9.png)](https://github.com/versionpress/versionpress/labels/scope%3Aworkflows) Things like branching, merging, cloning, pulling etc.
 - [![image](https://cloud.githubusercontent.com/assets/101152/14431218/f5e8e6b2-0004-11e6-93c9-6cae1f7c3eb2.png)](https://github.com/versionpress/versionpress/labels/scope%3Atests) Automated tests.
 - [![image](https://cloud.githubusercontent.com/assets/101152/14431111/79ff78c2-0004-11e6-9aea-9421ad1d15cc.png)](https://github.com/versionpress/versionpress/labels/scope%3Adev-infrastructure) Things regarding development environment like IDE settings, build scripts etc.

We also historically have labels like `scope:website`, `scope:docs`, `scope:blog` etc. but those are managed via separate repositories now.


### Sizes

The effort is estimated using the `size:` labels using T-shirt-like sizes of L, M, S etc.

Note: sizes are not priorities.

### Other

- [![image](https://cloud.githubusercontent.com/assets/101152/14431391/c2459624-0005-11e6-961b-0182c800d5d4.png)](https://github.com/versionpress/versionpress/labels/needs-migration) – such issues change the storage format and require proper migration between two VersionPress versions. (Currently, we do not have migrations which means that if a release contains one or more `needs-migration` issues, full deactivation and re-activation is required. See [#275](https://github.com/versionpress/versionpress/issues/275).)

## Imported issues 1..522

In the early days, we used JIRA and the Czech language to track the project (*bad* decision in retrospect :sweat_smile:), with the earliest issues not even up to the common standards as we were a team of two and discussed many things face to face.

In October 2015, we decided to move to GitHub and take the project **history** with us, both on the repo level (no "initial commit" with thousands of lines of code) and the issues. The issues were not fun as we needed to write a migration script, fight the GitHub API limitations (e.g., dates cannot be set properly) and eventually translate the issues to English. But there's valuable information in there so we didn't want to throw that part of the project history away.

Still, please consider **issues #1 through #522 "quick and dirty"** – the translation may be poor, the issues may not explain everything in detail, etc.

For newer issues, we try to make them useful and high-quality; they are one of our key artifacts.
