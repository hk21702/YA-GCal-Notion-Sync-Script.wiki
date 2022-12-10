## Notion API/Integration Setup

Head to the Notion [integration site](https://www.notion.so/my-integrations) and create a new integration. You may name it whatever you'd like, just make sure that you select the correct associated workspace and give the integration full content capabilities. Comment capabilities are not required. Afterwards, you can simply submit. Keep your integration as an internal integration. Save your internal integration token for use later in the setup process. For your own security and safety, make sure you do not share this token with others! 

## Database

Use a full-page database. Not an inline one. The Notion API seems to dislike inline databases. You can just embed the database as a view in your other pages if you would like, the root database just can't be inline. If you intend on modifying the names of properties, take note of the script constants<sup>[?](#script-constants)</sup> that refer to the different properties. 

Set up your database with the following properties. You may add additional properties or reorder them, but the ones shown are required.

![Database Image](https://github.com/hk21702/YA-GCal-Notion-Sync-Script/blob/main/images/database.png?raw=true)

| [Default Property Name](#default-property-names)| Property Type | [Editability](#editability) | [Script Constant](#script-constants)  |
| ---- | ---- | ---- | ----|
| Name | Title | ✅ Editable | NAME_NOTION |
| Date | Date | ✅ Editable | DATE_NOTION |
| Tags | Multi-select | ✅ Editable | TAGS_NOTION |
| Calendar | Select | ⚠️ Editable with Restrictions | CALENDAR_NAME_NOTION |
| Location | Text | ✅ Editable | LOCATION_NOTION |
| Description | Text | ✅ Editable | DESCRIPTION_NOTION |
| Event ID | Text | 🚫 Do Not Edit | EVENT_ID_NOTION
| Calendar ID | Select | 🚫 Do Not Edit | CALENDAR_ID_NOTION |
| Last Sync | Date | 🚫 Do Not Edit | LAST_SYNC_NOTION |

<details>
<summary> Alternative database table that may be easier to interpret. </summary>

|Default Property Name| Name | Date | Tags         | Calendar | Location |Description | Event ID | Calendar ID | Last Sync |
|----- | ----- | ---- | ------------ | -------- | ----------- |----------- | -------- | ----------- | --------- |
|Property Type| Title | Date | Multi-select | Select   | Text |Text        | Text     | Select      | Date      |
|Editability| ✅ Editable | ✅ Editable | ✅ Editable | ⚠️ Editable with Restrictions | ✅ Editable| ✅ Editable | 🚫 Do Not Edit | 🚫 Do Not Edit | 🚫 Do Not Edit |
|Script Constant| NAME_NOTION | DATE_NOTION| TAGS_NOTION| CALENDAR_NAME_NOTION| LOCATION_NOTION| DESCRIPTION_NOTION| EVENT_ID_NOTION| CALENDAR_ID_NOTION| LAST_SYNC_NOTION|

</details>

#### Default Property Names: 
The listed property names are the default names. You may change them, but these modification needs to also be applied to the constants at the top of the script.

#### Editability:
**_Do not touch the values under Event ID, Calendar ID, or Last Sync._**
Name, Date, Tags, Calendar, Description can all have its values be modified by the user. Do note that the script expects that the Calendar selected matches what is defined as the calendar name (The dictionary key, not the value) in the CalendarIds file.

#### Script Constants:
Script constants are just the constants in the script that correspond to each property. Don't worry about them if you do not plan on changing the default behavior or deviating from the default property names. See the [extra customization page](https://github.com/hk21702/YA-GCal-Notion-Sync-Script/wiki/Extra-Customization) for more info.

### Connect with Integration
Connect your database with the Notion Integration you set up earlier! On the top right corner of Notion, you should see a button labeled with three dots. Click on it, then **Add Connections** at the bottom of the popup. Search for the integration you made earlier and select it!

### Tags (Optional Step)
There are a few tags you may wish to setup in order to have access to a number of features such as **deletion of events through Notion** and **ignoring specific Notion event entries when syncing.** They are not strictly necessary for the script to function correctly, but are nice to haves.
<details>
<summary> Optional tag features </summary>
Tag `Cancelled/Removed` to _Tags_ such that you may delete events from Notion. The color does not matter. This can also be changed to a different name if as long as you modify the global variable in the main script.

Also, add the tag `Ignore Sync` to _Tags_. This tag will make it such that that page will not sync to GCal, and events with a matching event ID will not be synced from GCal.
</details>

## Google Apps Script Setup

Go to [Google Apps Scripts](https://script.google.com/home/start) and create a new project.

### Scripts

Copy the contents of `main.js` and `calendarIds.js` from this Github repository into separate files within your project. Naming your file is not required but is recommended!

### Adding the Calendar Service

In the editor view which you should still be in currently, click the plus button next to **Services**. Then, in the popup, set the identifier field to ```Calendar``` or just search for the Google Calendar service. Then go ahead and click **add** on the popup and the calendar service should be added to the project.

### Setting up your keys

Go into your project settings within Apps Script by clicking the cogwheel icon on the left side of the screen.

At the bottom, you will see a Script Properties section with the button **Edit script properties**. Click this once. Then click the button **Add script property** twice. Two new lines of text fields should show up.

Now to set up the database ID. Set one of the **Property** fields to `DATABASE_ID` and set its corresponding **Value** to the **LINK/URL** of the database that you wish to use. There is no need to extract the database ID itself from the link.

Next we'll add the Notion integration token. Set the **Property** field to `NOTION_TOKEN`. Set its corresponding **_Value_** to the Notion Internal Integration Token we got from earlier. If you have multiple integrations for some reason, this must be the integration you shared the database with.

Click the **Save script properties** button once you're all done to save!

Your end result should look something like this.

![Script Keys Image](https://github.com/hk21702/YA-GCal-Notion-Sync-Script/blob/main/images/script_keys.png?raw=true)

#### Adding Calendars

By default, the script will only sync with your primary google calendar. If you wish to add more, or ignore the primary calendar, you will need to modify the calendarIds.js file. You will need to add the calendar's ID as well as an arbitrary name you want to call it. Note that the name you assign to a given calendar ID must be unique!

You can find you calendar ID by going to your calendar's settings, and going to the *Integrate Calendar* section. The ID is the one labeled *Calendar ID* and will look something like ```abcdefg1234@group.calendar.google.com```. Note that this process shouldn't be required for your primary calendar. By default, the calendarIds.js file is already setup to handle that by using the primary keyword.

### Triggers

Triggers is an Apps Script feature that allows for the script to be ran automatically based on a variety of events. Triggers can be set to activate at a certain time, every x amount of time, whenever your Google Calendar is updated, and more!

Click the **clock** icon on the left side of the screen to get to the triggers page. Then add a trigger with settings of your choosing. ***The function to be run should be set to ```main```***

You can have multiple triggers. It is recommended that you have one based on a time interval of your choosing, and another based on your Google calendars being updated. 

To set up the calendar update trigger, set the **event source** to be ```From calendar``` and fill out the **owner email field**.

To set up interval based triggers, set the **event source** to ```Time-driven```. Pick anything for the type of time based trigger though it should probably be set to something like every 15 minutes.

### First Run
Once you got to this point in the process, you should be all done with the setup! It is recommended that you manually trigger the script once though so you can give your script access to GCal. Go back to the main script by clicking the button on the left hand side that looks like ```< >``` labeled editor. Make sure that the script being shown is the big main one. Then, ensure that the drop down menu next to the Run and Debug buttons is set to ```main```. Then, you can click **Run** or **Debug** to run the script! On your first run, the script will ask you to give access to GCal. A popup should come up asking you to sign in, give access, and all that. Do as its told and allow the script to access GCal.