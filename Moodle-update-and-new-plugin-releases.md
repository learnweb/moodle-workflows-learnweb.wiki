Moodle updates it's core every half year and all Learnweb plugins have the goal to support it. Updating our plugins is a and very important process and should be done carefully. As the steps are quite repetitive for every update, this checklist helps you adapting plugins and releasing a qualitative new version of a plugin.

---

### Moodle Update Checklist:

1. Read the [release notes](https://moodledev.io/general/releases) and developer updates for the new moodle version. Are there deprecated classes/functions that the plugins uses? Did the structure of core classes change that could effect my code? Check these changes and adapt your code if needed. This is the most important step! Take it very serious, as otherwise errors will occur and your plugin can not support the new version!!!

    1.1. Check if the UI of moodle had updates. The UI is based on [bootstrap](https://getbootstrap.com/). Sometimes new moodle version change the bootstrap version. Adapt your mustache templates if needed.

2. If you have a local moodle instance, upgrade the core to new version. Then run all your PhpUnit- and Behat-tests. They should run without errors. Check in PhpUnit for deprecations (they appear in the cli if you run the tests at the end of the tests).

    2.1 Indepently if you have automated testing, go to your local moodle instance and click yourself through different use cases. Especially rare use cases and use cases that could provoce errors.

3. If you have the `local/codechecker` plugins installed (which you should!), update it to the newest version and let it run. Adapt your code to the newest code.

Now your plugins is almost good to go. Now you can start the [release](https://github.com/learnweb/moodle-workflows-learnweb/wiki/Release-Checklist) process.  