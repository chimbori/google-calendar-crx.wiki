Google Calendar for Chrome 1.5+ uses the industry-standard OAuth protocol to fetch your calendar. Once authorized, it remembers that you granted permission, and will not request it every time you start Chrome.

## Why is it required?

Google turned off [version 2 of the Google Calendar Data API](https://developers.google.com/google-apps/calendar/v2/developers_guide_protocol) in November 2014. All apps at this point need to use OAuth-based authentication.

## Why is it better?

Several users have, in the past, reported problems seeing their calendar events if they had not logged on to the Google Calendar web app in several days. Using OAuth ensures that Google Calendar for Chrome always has the necessary authorization to fetch your calendar events. So if you depend on seeing your events in the dropdown instead of in the full web app, you will no longer see a blank calendar, even if you haven’t logged in to the web app in a long time.

## What will happen if I don’t authorize it?

Since OAuth is the only supported means of authorizing Google Calendar for Chrome 1.5+, it will stop showing events if not authorized. It will still remain installed, but will not be able to show any events.

# Troubleshooting

If you are having trouble authorizing, please follow the steps below:

1. **Minimize all Chrome windows** and see if there is an authorization dialog lurking below all the windows. [crbug.com/428856](http://crbug.com/428856) If there is, simply authorize it and you should be able to continue.

1. If there was no dialog in the step above, or if authorizing it did not change anything, **Restart Chrome**.

1. If that does not fix the authorization issue, then **Sign Out of Chrome**, and sign back in. [Detailed instructions are available on the Chrome Support site](https://support.google.com/chrome/answer/2390059). Several users have reported that this fixes the issue (which means this is a Chrome issue, not specific to this extension.)

1. If that fails too, **uninstall this extension, and reinstall** it from the Chrome Web Store.

1. If nothing seems to work, [please **report an issue** with detailed logs](https://github.com/manastungare/google-calendar-crx/wiki/Submitting-a-bug-report).