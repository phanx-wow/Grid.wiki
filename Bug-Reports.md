Following these instructions will ensure that your bug report is useful, and that we can find and fix the problem quickly!

### 1. Check for a newer version of Grid.

Please make sure you are using the [latest release version](https://mods.curse.com/addons/wow/grid) before reporting a bug. If it&#8217;s been a while since the last release, you might also try a [beta version](https://wow.curseforge.com/addons/grid/files/).

### 2. Check to see if the bug was [already reported](https://wow.curseforge.com/addons/grid/tickets/?status=+&type=d).

Please do not submit new reports about issues that already have an open ticket. Instead, check the ticket to see if you can provide any more information that the original submitter did not provide. The more information you can give us, the faster we can find and fix the bug.

However, if you do not have new information to add, please don't post a comment just to say &#8220;me too&#8221; or repeat information that someone else already posted. These types of comments just clutter up the ticket and make it harder to read.

### 3. Disable all other addons, including Grid plugins.

Many issues reported to us are actually caused by outdated plugins. While plugins do interact with Grid, they are separate addons written and maintainted by separate authors, and the Grid team cannot provide any support for them. If the problem only happens when a plugin is enabled, contact the plugin&#8217;s author instead.

### 4. Switch to a new profile in Grid with default settings, and then reload your UI.

If you&#8217;ve been using Grid for a long time, you may have settings saved in your profile that aren&#8217;t used by current versions of Grid, or your saved settings may have gotten corrupted. Switching to a new profile with default settings is a quick and easy way to find out if something in your settings is triggering the bug.

If the problem *does not* happen with default settings, please include your saved settings file with your bug report. This file is located in `World of Warcraft » WTF » Account » <YOUR ACCOUNT ID> » SavedVariables » Grid.lua`

### 5. Install [Bugger](https://mods.curse.com/addons/wow/bugger) to check for Lua error messages.

If you already have BugSack, Swatter, or a similar addon installed, you can use that instead.

If you absolutely do not want to (or can&#8217;t) install a custom error display, please at least enable the &#8220;Show Lua Errors&#8221; option under Interface Options » Help, and mention in your report that you don&#8217;t have a custom error display, so we know we still need to check for certain types of errors; the default error display does not show errors that occur early in the loading process.

You should only include the *first* error message that appears. Usually, subsequent errors are actually caused by the first error, and do not actually indicate a separate bug in Grid.

Please **do not** include the lists of local variables or installed addons that may be shown after the actual error message. This information is almost never useful, and just clutters up your report.

### 6. Submit a bug report:

Report bugs in the [CurseForge ticket tracker](https://wow.curseforge.com/addons/grid/tickets/?status=+&type=d). You will need to create a Curse account first, but this only takes a few seconds.

Please **don&#8217;t** report multiple bugs in a single ticket. If you do, it takes longer to find and fix them, because we have to spend time creating new tickets for the additional bugs, and it&#8217;s often hard to tell which information goes with which bug. If you are reporting multiple bugs, please submit multiple tickets!

The following information should be provided in any new bug report. Remember, the more information you can give us, the faster we can find and fix the bug. If you don&#8217;t give us enough information, we may not be able to find the bug at all.

1. Grid version
2. WoW version, region, and language
4. Step-by-step instructions we can follow to make the bug happen
5. What you think should happen when you follow those steps
6. What actually happens for you instead
7. The exact text of the first error message that appears
8. Saved settings file, if the bug is related to your settings (Step 4)
9. Screenshot, if the bug is graphical

#### Tips:

- Don&#8217;t use relative terms for versions like &#8220;latest&#8221; or &#8220;newest&#8221;. Use the actual version numbers!
- If you aren&#8217;t sure what version of Grid you&#8217;re using, check the `Grid.toc` file in the addon&#8217;s folder.
- If you aren&#8217;t sure what version of WoW you&#8217;re playing in, check the lower left corner of the login screen, or type `/dump GetBuildInfo()` in-game.

#### Submitting Patches:

If you&#8217;ve already fixed the bug yourself, please [fork the repo on GitHub](https://github.com/Phanx/Grid), submit your changes there, and submit a pull request. Alternatively, attach a patch file or your modified Grid file(s) to your ticket.