This software is used to run a broadcast radio station.  We have included hooks to play MP4's to see if it is a viable solution for you tube live streamers who are just playing archived content.  You Tube streaming is experimental now.

# Certificates

Regenerate the TLS certs and keys should be the first step in setting up.  TLS is used for the content store (NATS) and the data base (postgresql).  See [How To](https://github.com/nh3000-org/nh3000/wiki)  this base code was forked from this repository.

#  Software Requirements

* Postgresql [postgresql.org](https://www.postgresql.org/)
* NATS [nats.io](https://nats.io/)

Postgresql is used to manage system definitions ie: schedule, inventory etc...

NATS is used to store the mp3's or mp4's for playback. Here is a [How To](https://github.com/nh3000-org/nh3000/wiki/NATS-Server-Setup).

Video requirements may include ffmpv...(WIP)

# Hardware Requirements

* 32 Gb Memory
* 4 ssd's as 1 boot drive  and 1 Hardware Raid Raid with 3 drives
* Modern Day Graphics Card 
* Intel Zeon Processor 
* 1 Audio Sciences Audio Card for Balanced Output
* Cabinet and power supply to support above
* 2 network connection network card 1 Gb

Some Options

Looks like the server is going to cost 5k each and need 2.

[HPE ProLiant ML110 Gen11 5416S 2.0GHz 16-core 1P 32GB-R VROC 8SFF 800W RPS Server](https://www.newegg.com/hpe-proliant-ml110-gen11-tower/p/0XP-00VY-00AY3?Item=0XP-00VY-00AY3&SoldByNewegg=1)

[Dell PowerEdge T150](https://www.newegg.com/server-system-configurator/PowerEdge-T150-Server/59-155-957)

[Audio Science Sound Card](https://www.audioscience.com/internet/products/sound_cards/asi581x.htm)

[Graphics Card](https://www.newegg.com/p/pl?d=NVIDIA+GeForce+RTX+4060+Ti)

[Optimod](https://www.orban.com/overview-optimod-5950-audio-processor)

[Business Router](https://www.neweggbusiness.com/product/product.aspx?item=9b-0xp-000a-005d9)

# Networking

You will need a network engineer on site for configuration.

Create a private network on 10. address space.

Put all internet facing devices on this network.

Create a VPN for each user on the router.

Forward ports a necessary from the cable modem.

A convenience HTTP interfaces is available to upload and process a stub.  Point your browser to "http://IPADDRESS:8080/upload" once you are connected to the VPN.

# Business class Internet Connection

This is a single computer offering a remote desktop and radio station control.  Individual assets or batch upload is supported (stub).  Automated and on-demand reports.  This computer plays the broadcast based on the configuration provided by the schedule.

# Windows Remote Access From Ubuntu Virtual Machine Not Needed for Upload and Download

This is used to run the application locally through the VPN

Install VirtualBox 

In VirtualBox:

* Install latest Ubuntu with bridging network

* Follow Remote Access instructions below

* Get the binary application from the WIKI




# Remote Access

Install the VPN as per your routers instructions.

Connect to the VPN.

Connect to the Remote Desktop, using [Remmina](https://remmina.org/).  NEVER log out just disconnect the RDP client. 

Move your content using a FTP client.

Then use the application to import the stub.


FTP your stubs/content to the server to be used by the application.


# Schedule

The core of the player is the schedule which defines how the items are played.

# Billing

A third party billing system is required. Quick-books for example.  The system keeps track of traffic and provides an export that can be used to generate billing.  Each inventory in addition to schedule placement contains a start and stop date down to the minute.  This feature along with traffic provides everything necessary to manage add campaigns. 

Use the ALBUM portion of the Inventory to link adds to quick books.

