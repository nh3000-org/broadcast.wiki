# Use Case

Put broadcast signal and administrative at a tower location.  Remote studio for content creation.  The administrative client can work through the vpn but will use much more bandwidth then using the remote desktop.

# Network Flow

The software is designed to run on a Linux server with a desktop.  A VPN connection to the network and then a Remote Desktop to the server is used for administration.  Layer 3 (VPN) or Layer 2 (MPLS)
will both work but MPLS provides better security.  Consult with your network engineer for additional information.

Another method uses Cloudflare vpn capabilities,  This is by far the easiest.

# Inventory

## ADD/CHANGE/DELETE

Inventory items can be maintained here.  Adding an item requires a upload of the content after saving.  It may be necessary to move the ADD window to access the file browser.  Browse to the README.txt to start importing.  Any errors are stored under the messages tab.  Use the three-lines to access different interface options.  For further instructions see:  [Messaging Wiki](https://github.com/nh3000-org/nh3000/wiki).

Inventory is an mp4 in 192k export format.  Recommended equipment for voice tracking:

*  Microphone - xlr SMC 57 or SMC 57 BETA
*  Mixer that supports two channel recording and a USB 3 interface to the computer
*  Software Audacity on the computer

If the studio is going to be used to record artists, the more mics and a larger mixer is needed.  Cuebase is a good option for multi-track recording software.

**Each entry in the stub must be unique!!!**

##  Import Stub

Browse to the location of your working copy

# Schedule 

## Export Stub

To enable a remote program directory to build a weekly/daily upload of content, a stub is provided. The stub is created on the server and can be zipped and downloaded to a local machine.  New categories CAN NOT be generated here.  A new category must be created through the interface, and a new stub created and downloaded.

## Stub Contents

The contents of each category is an mp3 using the name format of ARTIST-SONG-ALBUM.mp3.  The dashes are mandatory. For TOP40 category, each entry may have three segments:

*  ARTIST-SONG-ALBUM.mp3
*  ARTIST-SONG-ALBUM-INTRO.mp3
*  ARTIST-SONG-ALBUM-OUTRO.mp3

This adds the ability to introduce new songs, the INTRO/OUTRO is based on even or odd seconds.  When a song is moved to another category, the INTRO/OUTRO segments are deleted   

## Stub Rotation

Rotate the stub by unzipping the original stub and fill it with content.. Transfer the stub to the broadcast server and import it.

## Export Stub For Restore

In the Inventory screen, select Export Stub to write an Importable Stub to the FS.  The defalt location is /home/user?/backup/stub

## Sync DB to FS

Sync the database to the file system.  Any item not on the File System is deleted from the DB

## Maintenance

To facilitate rapid building, a copy function is available to copy from one day to another day.

# Categories

### NWS - News Weather Sports

NWS is used to insert a controlled segment into the broadcast schedule at the top of the hour.  After the segment is played then it is deleted from the system.  To pre-load a drive time NWS, put 3 segment in the category.

After the segment is played, it is deleted.  To prepare a 3 segment NWS create 4 entries.

### NEXT - Next

NEXT is a special category which will play after the current segment is played.

Each segment is deleted after playing once.


**Each entry in the stub must have a unique name !!!**

# ONAIR

Any problems encountered during broadcast, are written to the Messages Tab in the user interface.

A good sound card is  [Audio Science ASI5811](https://www.bsiusa.com/product/accessories/audiocards/audio-science-asi5811/) Which supports broadcast inputs and outputs, which can be used in the studio and tower. For studio use, the requirements for the mixer are changed.  I personally think usb to the computer from a mixer is more versatile

# MESSAGES

This is the log of important information about the broadcast stack.  You can erase all messages in this queue from the Logon Tab.

