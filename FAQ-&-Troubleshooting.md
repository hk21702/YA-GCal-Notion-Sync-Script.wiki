## Why do all my events show up on the Notion calendar on the same day?

Make sure that you Notion calendar is showing by Date, not sync date! Sync date is an internal property used by the script that you mostly do not care about and should just leave a lone. The date property you probably want to use for your calendar is ```Date```.

## No events show up but there is no error message in the console.

Try doing a full sync. Set the constant `FULL_SYNC` to `true` and then manually run the script as normal. This refreshes the sync token such that the GCal API will give the script information about all the events in the calendars, not just the ones it thinks haven't been updated yet. Remember to reset `FULL_SYNC` to `false` after your sync run because keeping it on can cause issues with events showing up later on if you have a lot of events and is also just less efficient.

## The console says that some event is cancelled, but then says that it can't find the corresponding page in Notion.

This is usually harmless. Most of the time it is caused by a weird quirk in GCal and its sync token and deleted/cancelled events. Typically using the GCal sync token means that the GCal API will only list new events and event updates that it thinks it hasn't ever told the script before in previous runs. However, for some reason, the API sometimes will return deleted events for multiple runs. Since the page most likely has been archived on the first time the cancellation showed up, the script won't be able to find the event and thus will just ignore it.

Other times, the event was just created and then deleted before the script had a chance to sync. For instance, on the first run or a full sync, the API will list events that were deleted before, but these events may have never been pushed to the Notion database in the first place. This situation is also harmless.

## I got an execution timeout error!

You may have too many events that are being synced such that Google Apps script hit its limit and decided to stop running the script. Unfortunately, there isn't much that can be done about this. Try syncing only one calendar at a time. Maybe split events up into more calendars. The first full sync will be the most painful as afterwards, the script only takes into consideration events that have been updated, or have been created since the last run.

## How many events will the script pull?

By default, per calendar, the script will grab all events, starting from 30 days prior to the current date. Recurring events seem to be limited up to 30 reptations. These settings can be tinkered with in the script, but be warned, there are hard limits set by the GCal API! If you have too many events to be synced, you may run into an execution runtime error, where the script doesn't get to finish before Google Apps script decides to give up on it.