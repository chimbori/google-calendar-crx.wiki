## I am already signed in to Google Calendar; why do I need to sign-in separately?

Google Calendar for Chrome 1.5+ uses the industry-standard OAuth protocol to fetch your calendar. Once authorized, it remembers that you granted permission, and will not request it every time you start Chrome. Google turned off [version 2 of the Google Calendar Data API](https://developers.google.com/google-apps/calendar/v2/developers_guide_protocol) in November 2014, which had earlier made it possible to re-use your browser credentials. This is no longer permitted, and all apps at this point need to use OAuth-based authentication.

## I have multiple Google accounts, how can I see events from calendars in both accounts?

There are two ways: let’s assume your accounts are called `Personal` and `Work`. Personal account has two calendars, `Personal-Main` and `Personal-Secondary`. Work has two calendars, `Work-Main` & `Work-Secondary`.

- Sign in to your `Work` account in a browser, and share your `Work-Main` & `Work-Secondary` calendars with your `Personal` account (e.g. personal@gmail.com). Then sign in to Google Calendar for Chrome using your `Personal` account, and you will see all four calendars.

    [Instructions on how to share calendars are available here](https://support.google.com/calendar/answer/37082).

- Create a separate Chrome profile for each account, `Personal` and `Work`. You can then keep your `Personal` calendars separate from `Work`, but still access them in two different windows.

    [Instructions on how to create a separate Chrome profile are available here](https://support.google.com/chrome/answer/142059).

## I’m stuck on the `Authorizing…` dialog for a long time.

Follow the steps in this [[Troubleshooting]] guide.

## What about Tasks?

This is a Chrome extension for Google Calendar, not Google Tasks. Although the Web UI combines both of these for convenience, there is simply no space in a single extension to put both products together. There is a separate [Chrome extension for Google Tasks](https://chrome.google.com/webstore/detail/google-tasks-by-google/dmglolhoplikcoamfgjgammjbgchgjdd) that we recommend you use.