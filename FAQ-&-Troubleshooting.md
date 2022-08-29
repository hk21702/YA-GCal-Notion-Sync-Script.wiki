## Why do all my events show up on the Notion calendar on the same day?

Make sure that you Notion calendar is showing by Date, not sync date! Sync date is an internal property used by the script that you mostly do not care about and should just leave a lone. The date property you probably want to use for your calendar is ```Date```.

## No events show up but there is no error message in the console.

Try doing a full sync. Set the constant `FULL_SYNC` to `true` and then manually run the script as normal. This refreshes the sync token such that the GCal API will give the script information about all the events in the calendars, not just the ones it thinks haven't been updated yet. Remember to reset `FULL_SYNC` to `false` after your sync run because keeping it on can cause issues with events showing up later on if you have a lot of events and is also just less efficient.