Google Calendar for Chrome 1.5+ uses the industry-standard OAuth protocol to fetch your calendar. Once authorized, it remembers that you granted permission, and will not request it every time you start Chrome.

If you are having trouble authorizing, please follow the steps below:

1. **Minimize all Chrome windows** and see if there is an authorization dialog lurking below all the windows. [crbug.com/428856](http://crbug.com/428856) If there is, simply authorize it and you should be able to continue.

1. If there was no dialog in the step above, or if authorizing it did not change anything, **Restart Chrome**.

1. If that does not fix the authorization issue, then **Sign Out of Chrome**, and sign back in. [Detailed instructions are available on the Chrome Support site](https://support.google.com/chrome/answer/2390059). Several users have reported that this fixes the issue (which means this is a Chrome issue, not specific to this extension.)

1. If that fails too, **uninstall this extension, and reinstall** it from the Chrome Web Store.

1. If nothing seems to work, [please **report an issue** with detailed logs](https://github.com/manastungare/google-calendar-crx/wiki/Submitting-a-bug-report).