## Notion API/Integration Setup

Head to the Notion [integration site](https://www.notion.so/my-integrations) and create a new integration. You may name it whatever you'd like, just make sure that you select the correct associated workspace and give the integration full content capabilities. Comment capabilities are not required. Afterwards, you can simply submit. Keep your integration as an internal integration. Save your internal integration token for use later in the setup process. For your own security and safety, make sure you do not share this token with others! 

## Notion Database

Use a full-page database, not an inline one. The Notion API seems to dislike inline databases. You can still embed the database as a view in other pages, the root database just can't be inline. If you intend on deviating from the default property names and plan to modify them, take note of the script constants<sup>[?](#script-constants)</sup> that refer to the different properties. 

Set up your database with the following properties. You may add additional properties or reorder them, but the ones shown in the table below are required.

![Database Image](https://github.com/hk21702/YA-GCal-Notion-Sync-Script/blob/main/images/database.png?raw=true)

| [Default Property Name](#default-property-names)| Property Type | [Editability](#editability) | [Script Constant](#script-constants)  |
| ---- | ---- | ---- | ----|
| Name | Title | ✅ Editable | `NAME_NOTION `|
| Date | Date | ✅ Editable | `DATE_NOTION `|
| Tags | Multi-select | ⚠️ Editable with Restrictions | `TAGS_NOTION `|
| Calendar | Select | ⚠️ Editable with Restrictions | `CALENDAR_NAME_NOTION `|
| Location | Text | ✅ Editable | `LOCATION_NOTION `|
| Description | Text | ✅ Editable | `DESCRIPTION_NOTION `|
| Event ID | Text | 🚫 Do Not Edit | `EVENT_ID_NOTION`
| Calendar ID | Select | 🚫 Do Not Edit | `CALENDAR_ID_NOTION `|
| Last Sync | Date | 🚫 Do Not Edit | `LAST_SYNC_NOTION `|

<details>
<summary> Alternative database table that may be easier to interpret. </summary>

|Default Property Name| Name | Date | Tags         | Calendar | Location |Description | Event ID | Calendar ID | Last Sync |
|----- | ----- | ---- | ------------ | -------- | ----------- |----------- | -------- | ----------- | --------- |
|Property Type| Title | Date | Multi-select | Select   | Text |Text        | Text     | Select      | Date      |
|Editability| ✅ Editable | ✅ Editable | ⚠️ Editable with Restrictions | ⚠️ Editable with Restrictions | ✅ Editable| ✅ Editable | 🚫 Do Not Edit | 🚫 Do Not Edit | 🚫 Do Not Edit |
|Script Constant| `NAME_NOTION`| `DATE_NOTION`| `TAGS_NOTION`| `CALENDAR_NAME_NOTION`| `LOCATION_NOTION`| `DESCRIPTION_NOTION`| `EVENT_ID_NOTION`| `CALENDAR_ID_NOTION`| `LAST_SYNC_NOTION`|

</details>

#### Default Property Names: 
The listed property names are the default names. You may change them, but these modifications need to also be applied to the constants<sup>[?](#script-constants)</sup> at the top of the script. See the [extra customization wiki page](https://github.com/hk21702/YA-GCal-Notion-Sync-Script/wiki/Extra-Customization#changing-propertytag-names) for more info on how to do this.

#### Editability:
🚫 **_Do not edit the values for Event ID, Calendar ID, or Last Sync._** These properties are used by the script to save vital information. You may hide these properties in the database view.

✅ The user can modify Name, Date, and Description property values freely.

⚠️ For the Tags property, the only restriction is that the user should be careful with the names of tags. Some tag names are reserved to trigger special functionality with the script such as deletion of the event. Accidently using a reserved tag name while not intending to use the feature associated with that tag can result in unexpected behavior. See the tags setup section for more details.

⚠️ For the Calendar property, the user may modify the property, but they must make sure that the Calendar selected matches what is defined in the CalendarIds file. The script expects that the Calendar selected matches what is defined as the calendar name (The dictionary key, not the value) in the CalendarIds file.

#### Script Constants:
The script constants entry of the table is just a reference for the name of the constants defined at the top of the script<sup>[?](https://github.com/hk21702/YA-GCal-Notion-Sync-Script/blob/76d292691a727c4a4d698dc30358f6f1ff508fd7/main.js#L1-L18)</sup> that correspond to each property/tag. Don't worry about them if you do not plan on changing the default behavior or deviating from the default property/tag names. See the [extra customization page](https://github.com/hk21702/YA-GCal-Notion-Sync-Script/wiki/Extra-Customization) for more info.

### Tags (Recommended but Optional Step) 🏷️ 
There are a few tags you may wish to set up to have access to several features such as **deletion of events through Notion** and **ignoring specific Notion event entries when synchronizing. **They are not strictly necessary for the script to function correctly but are nice to have. Do note that if you do not wish to use some or any of these tag features **DO NOT USE THE RESERVED TAG NAMES**. You may have some nasty unexpected behavior if you accidentally use a tag with a reserved name.
<details>
<summary> Optional tag features </summary>

***

These tags should be registered to the Tags multi-select property. You don't need to apply them to anything for now. These steps are just for setting them up so you may use them in the future. The color of the tags is entirely up to you and can be modified without changes in the script.




| Default Tag Name | [Script Constant](#script-constants) | Corresponding Feature |
| --- | --- | --- |
| Cancelled/Removed | `CANCELLED_TAG_NAME `| Deletion of the event from both the Notion Database and GCal. The database entry in Notion will be archived (assuming you have `ARCHIVE_CANCELLED_EVENTS` enabled) and the corresponding GCal event will be removed. |
| Ignore Sync | `IGNORE_SYNC_TAG_NAME `| Makes it so that the script will ignore the event when synchronizing from Notion to GCal.  It will not try to create a new event in GCal corresponding to that database entry, and it will also not try to update a GCal event that matches the Notion entry with information present in the Notion database entry. |

***

</details>

## Connect with Integration
Connect your database with the Notion Integration you set up earlier! On the top right corner of Notion, you should see a button labeled with three dots. Click on it, then **Add Connections** at the bottom of the popup. Search for the integration you made earlier and select it!

## Google Apps Script Setup

Go to [Google Apps Scripts](https://script.google.com/home/start) and create a new project.

### Adding the Scripts 📄 

<img align="right" src="https://user-images.githubusercontent.com/28567881/208054464-c23cd89a-8671-4bc4-ae3e-c7126f3e2311.png" alt="Adding Scripts">

Once you've opened your new project, you should be on the editor page. If not, go to the editor page by clicking the button on the left-hand side that looks like ```< >``` labeled editor. You should notice that you are in a new file named `Code.gs`. Copy the contents of [`main.js`](https://github.com/hk21702/YA-GCal-Notion-Sync-Script/blob/cd01b199bab951bf8c0c8c9ba66f04eac790d135/main.js) from this GitHub repository into this file, replacing everything already in it. If you'd like, you can rename this file by hovering over the file name, clicking the three dots that appear, and then `Rename`. Naming the files is not required but is recommended!


Next, create a new script in your project. Click the big plus sign next to `Files` and then script. You can name this file whatever you'd like but the wiki will refer to this file as `calendarIds`. Copy the contents of the [`calendarIds`](https://github.com/hk21702/YA-GCal-Notion-Sync-Script/blob/cd01b199bab951bf8c0c8c9ba66f04eac790d135/calendarIds.js) from this GitHub repository into that newly created file in your project, replacing everything.

### Adding the Calendar Service 

In the editor view which you should still be in currently, click the plus button next to **Services**. Then, in the popup, set the identifier field to ```Calendar``` or just search for the Google Calendar API service. Then go ahead and click **add** on the popup and the calendar service should be added to the project.

![Adding the Calendar Service](https://user-images.githubusercontent.com/28567881/208050456-a6358a0a-f7c4-43cc-8879-e1c099e177be.png)

### Setting up your keys/script properties 🔑 

<img align="right" src="https://github.com/hk21702/YA-GCal-Notion-Sync-Script/blob/main/images/script_keys.png?raw=true" alt="Scripts Key Image">

Now it's time to "tell" your script your Notion Integration key and what Notion Database the script should interface with!

Go into your project settings within Apps Script by clicking the cogwheel icon on the left side of the screen.

At the bottom, you will see a Script Properties section with the button **Edit script properties**. Click this once. Then click the button **Add script property** twice. Two new lines of text fields should show up.

Now to set up the database ID. Set one of the **Property** fields to `DATABASE_ID` and set its corresponding **Value** to the **LINK/URL** of the database that you wish to use. There is no need to extract the database ID itself from the link.

Next, we'll add the Notion integration token. Set the **Property** field to `NOTION_TOKEN`. Set its corresponding **_Value_** to the Notion Internal Integration Token we got from earlier. If you have multiple integrations for some reason, this must be the integration you shared the database with.

Click the **Save script properties** button once you're all done to save!

#### Adding Calendars 📆 

By default, the script will only sync with your primary google calendar. If you wish to add more, or ignore the primary calendar, you will need to modify the calendarIds.js file. You will need to add the calendar's ID as well as an arbitrary name you want to call it. Note that the name you assign to a given calendar ID must be unique!

You can find your calendar ID by going to your calendar's settings and going to the *Integrate Calendar* section. The ID is the one labeled *Calendar ID* and will look something like ```abcdefg1234@group.calendar.google.com```. Note that this process shouldn't be required for your primary calendar. By default, the calendarIds.js file is already set up to handle that by using the primary keyword.

### Triggers ⏰ 

<img align="right" src="https://user-images.githubusercontent.com/28567881/208050908-a373c71b-a6b8-463d-819b-7c3d34f78b4c.png" alt="Interval Triggers Setup">

Triggers is an Apps Script feature that allows for the script to be ran automatically based on a variety of events. Triggers can be set to activate at a certain time, every x amount of time, whenever your Google Calendar is updated, and more!

Click the **clock** icon on the left side of the screen to get to the triggers page. Then add a trigger with settings of your choosing. ***The function to be run should be set to ```main```***

You can have multiple triggers. It is recommended that you have one based on a time interval of your choosing, and another based on your Google calendars being updated. 

To set up the calendar update trigger, set the **event source** to be ```From calendar``` and fill out the **owner email field**.

To set up interval-based triggers, set the **event source** to ```Time-driven```. Pick anything you'd like for the type of time based trigger and the interval though a good balance between avoiding getting rate-limited and having timely updates is 15 or 30 minutes.

For any trigger you can set the failure notification setting to be whatever you'd like it to be. It is just the frequency at which Google will email you if a trigger execution of the script failed. You can even set up multiple failure notification settings for a trigger by clicking the plus sign. It is best to not have the notification be set to immediate or be too frequent. In a failure scenario where you can't really do anything but wait such as if the Notion servers go down, you might end up getting spammed with email notifications about your trigger failing.

***

### First Run ⚡ 
Once you get to this point in the process, you should be all done with the setup! It is recommended that you manually trigger the script once though so you can give your script access to GCal. Go back to the main script by clicking the button on the left-hand side that looks like ```< >``` labeled editor. Then make sure that the script being shown is the big main one. Select your main script on the left side of the editor if you are not on it already. Then, ensure that the drop down menu next to the Run and Debug buttons is set to ```main```. Then, you can click **Run** or **Debug** to run the script! 

![image](https://user-images.githubusercontent.com/28567881/208058455-1b7f3b90-8496-48b9-bedd-13402af4ed8d.png)


On your first run, the script will ask you to give access to GCal. A popup should come up asking you to sign in, give access, and all that. Do as told and allow the script to access GCal.

## All Done! 🌸
Congratulations! The script setup is complete. If you run into any issues, please first check out the FAQ and Common Errors section of the wiki before creating an issue, but don't hesitate to open an issue if you do have any trouble. If you're adventurous, check out some of the extra customization options. Star and watch the repository and look out for any updates to the script that may include bug fixes or additional features.