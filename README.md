*This project has been created as part of the 42 curriculum by hmacedo-*

# netpractice
A 42 project for understanding network concepts

## Description
This project aim to tech you how to plan a network. So they give you 10 exercises to solve from the less dificult to the worst.

## Instructions
1. download a .tar file on project page
2. unziped the file and run the `run.sh` to init the server
3. access localhost:`serverport` on your browser if doesn't open
4. enter your login and start the resolution
5. in each level you must verify the correctness of the exercise so click on `Check Again`
6. for each correct level remember to click on `Get my Config` to download the resolution and after press `Next level`

## Resources
### TCP/IP addressing
In the simplest terms, TCP/IP addressing is the system of unique numeric labels assigned to every device (computer, phone, printer, server) connected to a network, so they can find and talk to each other.

Think of it like a postal system: IP addresses are the street addresses, and TCP is the mail carrier that makes sure the packages are split up, routed correctly, and reassembled.

### subnet masks
A subnet mask doesn’t just "split" an IP address; it defines the size of your local neighborhood. Without it, your device wouldn't know if it should send data directly to a neighbor or ship it out to the internet router.

### default gateways
If IP addresses are your "house" and subnet masks are your "neighborhood boundaries," then the Default Gateway is your "front gate"—specifically, the one and only door that leads out of your neighborhood and onto the public highway of the internet.

The Default Gateway tells your computer who to hand the mail to when the destination is outside the neighborhood.

### the diference between routers and switches
* A Switch is the mailroom inside your apartment building. It knows every single apartment and delivers packages directly to the correct door.
* A Router is the front gate to the entire building. It only cares about sending packages out to the city, or receiving packages from the city and handing them off to the mailroom.

### OSI layers
If networking is a language, the OSI Model (Open Systems Interconnection) is the grammar book. It is a conceptual blueprint created in the 1980s to standardize how all networking equipment and software should talk to each other.

It is split into 7 layers. Here is the golden rule to memorize right now: Every layer only talks to the layer directly above it and directly below it.
