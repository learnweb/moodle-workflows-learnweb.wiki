Wether you adapted your code to a new Moodle version or your plugin had many new features/changes, with releases a plugin declares a new stable version of itself. 

For learnweb plugins we have the following rule for releases:
 - Major releases always orientate on the newest Moodle version it supports (e.g. for Moodle 5.1 the release tag is v5.1-r1). Theses are the releases that adapt the plugin to the new Moodle version.
 - Minor releases that happen between major releases increase the release number of the major release (e.g. v5.1-r2, v5.1-r3...). Use minor releases for important bugfixes or features that can not wait for the next mejor release.

Every release follow the same steps. Follow the checklist below when releasing a new version.

--- 

### Checklist:

1. Write the changes since the last Release (from pull request, etc.) in the `CHANGES.md`. You don't have to write every change, but the most relevant ones for administrators and users (e.g. bugfixes, new features, UI changes).
2. Update your `version.php` for a new **release candidate**. We create release candidates because additional steps are needed before we can ensure that our plugin is stable:
    - `$plugin->version` => if a major release: `xxxxxxxx00` (x ist the current date). On minor releases only increment the last 2 digits
    - `$plugin->requires` => the version number of the minimum moodle version the plugin supports
    - `$plugin->supported` => array of version the plugins support `[from, until]`
    - `$plugin->maturity` => MATURITY_RC;
    - `$plugin->release` => the new release candidate number `vX.X-rcX`
3. Merge your release candidate branch with the main branch. Now it's time to update the plugin on [moodle.org](https://moodle.org). Navigate to the plugin and 
3. After merging the update pull request to main, create a `tag` with the release number. This tag is important as it sets the release commit.

