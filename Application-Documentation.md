# Login Screen 

For illustration purposes to show all the tabs that are hidden when in normal size.

![](https://github.com/nh3000-org/broadcast/blob/main/screenshots/1-login.png)

# Login

Enter the application password.  This de-crypts the on-disk settings and loads them for review.

![](https://github.com/nh3000-org/broadcast/blob/main/screenshots/2-login.png)

Then tap Try password. If the settings show up, the password is correct otherwise try again.

![](https://github.com/nh3000-org/radio/blob/main/screenshots/3-login.png)

Review the settings and accept the login settings..

![](https://github.com/nh3000-org/broadcast/blob/main/screenshots/4-login.png)

Accept the login settings.

Erase the messages in the logs by tapping Erase All Messages.

![](https://github.com/nh3000-org/broadcast/blob/main/screenshots/5-login.png)

# Messages

The application logs errors to the messages tab.  Messages can be entered here also.

![](https://github.com/nh3000-org/broadcast/blob/main/screenshots/1-messages.png)

To enter a message enter it here.

![](https://github.com/nh3000-org/broadcast/blob/main/screenshots/2-messages.png)

Then press the send button.

![](https://github.com/nh3000-org/broadcast/blob/main/screenshots/3-messages.png)


# Reports

![](https://github.com/nh3000-org/broadcast/blob/main/screenshots/1-reports.png)

If needed prompts for parameters show in a pop up.

![](https://github.com/nh3000-org/radio/blob/main/screenshots/2-reports.png)

# Inventory

The playlist is organized by category, the schedule is played by category as defined in the schedule. 

As a best practice, done edit a currently active schedule.

![](https://github.com/nh3000-org/radio/blob/main/screenshots/1-inventory.png)

Add a single inventory item.  Make Sure ARTIST, SONG, ALBUM is filled out.  Use ALBUM to synchronize ADS with your billing system.  Also, you must upload the content.

![](https://github.com/nh3000-org/broadcast/blob/main/screenshots/2-inventory.png)

Rest of inventory add. The song length and stats are filled out as the item gets played.

![](https://github.com/nh3000-org/broadcast/blob/main/screenshots/3-inventory.png)

Import a STUB.  This is a directory listing of all categories that will contain the mp3's.  ARTIST-SONG-ALBUM.mp3 format.  For TOP40 it is:

* ARTIST-SONG-ALBUM.mp3
* ARTIST-SONG-ALBUMINTRO.mp3
* ARTIST-SONG-ALBUMOUTRO.mp3

![](https://github.com/nh3000-org/broadcast/blob/main/screenshots/4-inventory.png)

Export a STUB,  includes the entrire inventory in the STUB.  This is a backup of the SYSTEM, withour the statistics.  Go to the CATEGORIES tab to export a blank STUB.

![](https://github.com/nh3000-org/radio/blob/main/screenshots/5-inventory.png)

Occasionally it is necessary to synchronize the database with the file system.  This removes all database entries without a corresponding backing track.

![](https://github.com/nh3000-org/broadcast/blob/main/screenshots/6-inventory.png)

# Schedule

Schedule is the heart of the system.  The onair player derives its actions from the schedule.

Generally, you would create a days schedule and copy it to other days.  Then you can modify it as needed, for example syndicated shows.

The schedule is partitioned into DAY-HOUR-SEQUENCE.  

Once the schedule is set, it usually does not change.

![](https://github.com/nh3000-org/broadcast/blob/main/screenshots/1-schedule.png)

Adding a single item is used to fine tune the schedule.

![](https://github.com/nh3000-org/radio/blob/main/screenshots/2-schedule.png)

Deleting a schedule item is also an option.

![](https://github.com/nh3000-org/broadcast/blob/main/screenshots/3-schedule.png)

Deleting a schedule item is also an option.

![](https://github.com/nh3000-org/radio/blob/main/screenshots/4-schedule.png)

Save the entry when you are done.

![](https://github.com/nh3000-org/broadcast/blob/main/screenshots/5-schedule.png)

# Categories

Categories defines the items on a schedule group.

![](https://github.com/nh3000-org/broadcast/blob/main/screenshots/1-category.png)

Export a STUB that is used to build content.  The export location is displayed at the bottom of the app.  Point your ftp client towards this to retrieve the stub locally.  The stub can be reused locally.

![](https://github.com/nh3000-org/broadcast/blob/main/screenshots/2-category.png)

Add a new category, then save it.  If you click on an existing category you may change its description or delete it.  For delete the category must be void of inventory items.

![](https://github.com/nh3000-org/broadcast/blob/main/screenshots/3-category.png)


