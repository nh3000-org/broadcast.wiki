# Disk Jockey Console


The console indicates where the player is in reguards to the schedule.

A basic assumption is that the category you want to insert into is NWS (News Weather Sports) or a DJ segment.

The system does not know the length of the talking segments so it assumes:

* NWS - 60 seconds (can vary) or 1 minute (Live Only)
* DJ - 300 seconds (can Vary) or 5 minutes (Live Only)

These segments are always pre-recorded. To go live simply record a blank segment and upload it.  

The live segments are precorded with 1 minute or 5 minutes or blank content to act as a placeholder.

This works by the dj looking for the segment and swithing at the board.

![](https://github.com/nh3000-org/broadcast/blob/main/screenshots/djconsole.png)

The DJ console displays relevent information about the current on-air and future schedule.


Notice the DJPM-181-PLAYONCE category, it will skip the on-air if there is no content loaded.

If the DJ prerecorded content it will play.

If the content is a placeholder then the DJ can use the board to  swicth to mic.