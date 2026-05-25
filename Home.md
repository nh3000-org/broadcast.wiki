This software is used to run a broadcast radio station.  We have included hooks to play MP4's to see if it is a viable solution for you tube live streamers who are just playing archived content.  You Tube streaming is experimental now.

Use mp3's for LPFM stations and WAV for High Power stations.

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

1x https://www.newegg.com/hpe-proliant-dl360-g12-p90002-005-tower/p/N82E16859319333

1x https://www.newegg.com/gigabyte-gv-r9060xtgaming-oc-16gd-radeon-rx-9060-xt-16gb-graphics-card-triple-fans/p/N82E16814932806?Item=N82E16814932806

1x https://www.newegg.com/msi-aegis-zs2-gaming-desktop-geforce-rtx-5080-amd-ryzen-9-7900x-32gb-ddr5-2tb-m-2-nvme-gen4-ssd-c7nvv-1278us-black/p/N82E16883151597

2x [Audio Science Sound Card](https://www.audioscience.com/internet/products/sound_cards/asi581x.htm) per server

2x https://www.newegg.com/creative-sound-blasterx-ae-5-plus/p/N82E16829102109

2x https://www.newegg.com/seagate-ironwolf-pro-st4000nt001-4tb/p/N82E16822185079
and 

[Audio Science Sound Card](https://www.audioscience.com/internet/products/sound_cards/asi581x.htm) per server



[Optimod](https://www.orban.com/overview-optimod-5950-audio-processor) at broadcast tower

[Business Router](https://www.neweggbusiness.com/product/product.aspx?item=9b-0xp-000a-005d9) at tower

# Networking

You will need a network engineer on site for configuration.

Create a private network on 10. address space.

Put all internet facing devices on this network.

Create a VPN for each user on the router.

Forward ports a necessary from the cable modem.

A convenience HTTP interfaces is available to upload and process a stub.  Point your browser to "http://IPADDRESS:8080/upload" once you are connected to the VPN.

# Business class Internet Connection

This is a single computer offering a remote desktop and radio station control.  Individual assets or batch upload is supported (stub).  Automated and on-demand reports.  This computer plays the broadcast based on the configuration provided by the schedule.

# User Security

Use the router to handle users

# Remote Access ADMIN

Install the VPN as per your routers instructions.

Connect to the VPN.

Install [NoMachine Remote Desktop Client](https://www.nomachine.com/) 

Access the desktop application.


# Remote Access for STUB

Access the VPN

Point your browser to the provided URL




# Schedule

The core of the player is the schedule which defines how the items are played.

# Billing

A third party billing system is required. Quick-books for example.  The system keeps track of traffic and provides an export that can be used to generate billing.  Each inventory in addition to schedule placement contains a start and stop date down to the minute.  This feature along with traffic provides everything necessary to manage add campaigns. 

Use the ALBUM portion of the Inventory to link adds to quick books.

