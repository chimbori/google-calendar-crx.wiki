## Connection / Authorization Issues

If you are having trouble authorizing, please follow the steps below. These steps have been tried and tested by several users, and by the last step, almost all problems have been resolved.

![image](https://cloud.githubusercontent.com/assets/343845/6008240/e0d1ef34-aad4-11e4-984d-0b9de7e3c286.png)

1. **Minimize all Chrome windows** and see if there is an authorization dialog lurking below all the windows. This is a [Chrome issue](http://crbug.com/428856) where a dialog can lie underneath everything else and thus very easy to miss. Simply authorize it and you should be able to continue.

1. If there was no dialog in the step above, or if authorizing it did not change anything, **Restart Chrome**.

1. If that does not fix the authorization issue, then **Sign Out of Chrome**, and sign back in. [Detailed instructions are available on the Chrome Support site](https://support.google.com/chrome/answer/2390059). Several users have reported that this fixes the issue (which means this is a Chrome issue, not specific to this extension.)

1. If that fails too, **Uninstall and Reinstall** from the Chrome Web Store.

1. If nothing seems to work, follow the instructions under [[Reporting an issue]].

## Bugs with the Quick Add feature

There are several issues with the Quick Add feature that are basically bugs in Google Calendar. It is not possible to fix them directly within this Chrome extension. [Please send feedback to Google directly, using the instructions](https://github.com/manastungare/google-calendar-crx/wiki/Bugs-with-Quick-Add-feature).

## Other Browsers

This is a Chrome extension using Chrome APIs. Some other browsers, e.g. Opera, Vivaldi, have chosen to implement a subset of the Chrome Extensions API, but they have not implemented the full API. If you encounter any problems running this extension on browsers besides Chrome, please report the issue to your browser vendor.