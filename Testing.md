Tests are an large part of the project, both in terms of size (currently about 50% of the codebase) and importance. The test suite is evolving all the time but the basics are relatively stable so let's get to them.


## Overview

In the early days of VersionPress, we didn't have a good way to answer a simple question "does this thing work at all?". Before every release, we just tried to click as many buttons in the wp-admin as possible, manually check that the commits look alright and hope for the best. It just didn't scale.

Sometime around 1.0, we decided to replace ourselves with **Selenium** and created what is now known as **end2end tests** ([repo link](https://github.com/versionpress/versionpress/tree/master/plugins/versionpress/tests/End2End)). They are slow but very thorough – they execute WordPress actions and check that the Git commits are right and that the database is in sync with the repo. If these tests pass, it's almost certain that VersionPress tracks all actions properly.

More recently, end2end tests were made more flexible to allow other type of "**workers**" beside Selenium, so for example now instead of clicking in the wp-admin, the tests can call **WP-CLI** commands to do the same actions. In the future, we will likely add a **REST API worker** as well.

These end2end tests have the greatest value to us and are run before every release. Their downside is that they take quite a bit of time (5-15 minutes or even more on slower hardware) and are inconvenient to run during the standard dev workflow (we're working on a CI solution that would run these tests on every push to a feature branch).

Which is why why have other types of tests as well:

- **Unit tests** cover small units of code. A great example are [tests for IniSerializer](https://github.com/versionpress/versionpress/blob/master/plugins/versionpress/tests/Unit/IniSerializerTest.php), basically describing our core storage format.
- **Integration tests** like [StorageTests](https://github.com/versionpress/versionpress/tree/master/plugins/versionpress/tests/StorageTests), [SynchronizerTests](https://github.com/versionpress/versionpress/tree/master/plugins/versionpress/tests/SynchronizerTests) or [GitRepositoryTests](https://github.com/versionpress/versionpress/tree/master/plugins/versionpress/tests/GitRepositoryTests). They touch external systems like the filesystem or the Git repo but are still relatively fast to execute and easy to set up.



## Configuration

To be able to run tests you have to create a test config. You can copy the sample from `plugins/versionpress/tests/test-config.sample.neon` to `test-config.neon` in the same directory. There are some variables you have to set:
 - `selenium > firefox-binary` — path to your Firefox executable (version 34 works),
 - `common-site-config`,
 - `sites` — here you can specify a list of your test sites (or just simple alter the `vp01`). 

#### For Windows users

Download Firefox Portable and set `firefox-binary` to `C:/Path/To/FirefoxPortable/App/Firefox/firefox.exe`.
Path to your site will be something like `C:/wamp/www/vp01`.

## Running tests

To run all tests just run `gulp run-tests` in `plugins/versionpress/tests`. The gulp task downloads Selenium and runs phpunit. You can run `gulp` to display help.

Some of end-to-end tests can be done using Selenium or WP-CLI, you can configure it in `test-config.neon` in section `end2end-test-type`.

**Tip:** The tests will create a WP site in given location if there isn't one.    
**Note:** The Selenium tests are not bullet-proof. They sometimes fail for unknown reasons. 

### Running tests from PhpStorm

It is also possible to run the tests from PhpStorm. Just right-click on desired directory / class (`tests` for all, `tests/Unit` for unit tests etc.) and choose Run. (For End2End tests with the Selenium worker, you need to start Selenium server manually.)