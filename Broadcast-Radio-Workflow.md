To generate radio content, a stub will be used.  The stub contains all of the categories that the schedule will play.  The music ones are currents and re-currents. 

Advertising has a different type of schedule where the number of spins is actually the number of minutes of advertising.

Ads can be entered through the stub but will not play.

To enable the adds to play aditional information is required that the GUI provides.

* A mask to tell the system what hour parts the add will play.
* The max number of spins per day.
* The max spins per hour.
* Expires on date.

There is a general setting to set the maximum minutes of Adds to play.

Advertising is defined by hour part that the ad is allowed to be played.

The DJ can voice track the adds to be played during their segments.

Advertising must be done in in the application to set the start,stop, hour parts max spins.  The application provides an upload feature.

Traffic will report the spins for the adds.  

Voices for the station should be divided into:

* DJMORNING - is a play once then delete
* DJAFTERNOON - is a play once then delete
* MUSICVT - is into/outro for currents

The MUSICVT

Rip the music as 192k mp3 with no extra data (like album cover)

The stub is a file based system where you will put content that can be imported to the schedule.  Each entry consists of a file name with specific elements with the format of:

ARTIST-SONG-ALBUM.mp3

To handle currents (new music) each entry will have 3 files, as illustrated below:

ARTIST-SONG-ALBUM.mp3

ARTIST-SONG-ALBUMINTRO.mp3

ARTIST-SONG-ALBUMOUTRO.mp3

Where intro/outro provides an intro or outro for each new song.  The player randonly selects an into or outro for the song when it is in the top40 category.  If the music is moved to another category then the intro/outro entries are removed.

For Advertising  use the album portion of the encoding to signify a billing interface.

This setup implies the following work flow:

## Music Director

Picks the songs and places them in the stub using the above attributes.  If the song is a top40, then voice tracking should be done.  The song is voice tracked with the intro/outro and placed in the stub.

## Administrator

The stub is moved to the server and imported.  It is wise to time the import during a song play to eliminated any errors related to timing.

## Access

The server is located at the tower.  I will be working out the exact logistics as more information becomes available.  Remote access to the system will not be allowed.  A VPN or something similar will be required.

