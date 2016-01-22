VersionPress has several categories of tests:
 - unit tests:
   - `plugins/versionpress/tests/Unit`
 - integration tests:
   - `plugins/versionpress/tests/StorageTests`
   - `plugins/versionpress/tests/SynchronizerTests`
   - `plugins/versionpress/tests/GitRepositoryTests`
 - end-to-end tests (done by Selenium or WP-CLI):
   - `plugins/versionpress/tests/End2End`
   - `plugins/versionpress/tests/Selenium`
   - `plugins/versionpress/tests/Workflow`

## Configuration

To be able to run tests you have to create a test config. You can copy the sample from `plugins/versionpress/tests/test-config.sample.neon` to `test-config.neon` in the same directory. There are some variables you have to set:
 - `selenium > firefox-binary` — path to your Firefox executable,
 - `common-site-config`,
 - `sites` — here you can specify a list of your test sites (or just simple alter the `vp01`). 

## Running tests

To run all tests just run `gulp run-tests` in `plugins/versionpress/tests`. The gulp task downloads Selenium and runs phpunit. You can run `gulp` to display help.

Some of end-to-end tests can be done using Selenium or WP-CLI, you can configure it in `test-config.neon` in section `end2end-test-type`.

**Tip:** The tests will create a WP site in given location if there isn't one.    
**Note:** The Selenium tests are not bullet-proof. They sometimes fail for unknown reasons. 

### Running tests from PhpStorm

It is also possible to run the tests from PhpStorm. Just right-click on desired directory / class (`tests` for all, `tests/Unit` for unit tests etc.) and choose Run. (For End2End tests with the Selenium worker, you need to start Selenium server manually.)