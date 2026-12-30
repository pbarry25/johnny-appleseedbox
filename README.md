# johnny-appleseedbox

![Vintage U.S. stamp of Johnny Appleseed, with a scrawled 'box' at the end](./jasb.jpg)

A privacy-first seedbox, for running locally or in the cloud.

## Oi, what are you on about here??

[Seedboxes](https://en.wikipedia.org/wiki/Seedbox) are a popular way in P2P setups (e.g. BitTorrent) to have a dedicated system share (seed) content (also can download content) separately of your other systems. This can be nice for a number of reasons, including reducing load on your 'daily driver' systems and separation of activity off your home network (when hosted in the cloud or elsewhere).

This initial swag at a README describes the pieces involved, with supporting files added soon.

## The goals of this project

Loosely gathered in no particular order:

* runs on both baremetal OR in a VM (or maybe in a container!)
* runs local or in a cloud provider
* uses a security-focused OS
* "always on" VPN that fails the network traffic **closed** (i.e. no traffic allowed through) in any adverse/unexpected conditions
* VPN provider as least shady as possible AND supports port forwarding (not many services support that these days, seems like)
* seeds torrents without any regular intervention needed

## The pieces!

Using a secure OS:

* [Alpine Linux](https://www.alpinelinux.org/)

Non-toxic VPN (hopefully) AND support port forwarding: 

* [AirVPN](https://airvpn.org/)

Reliable TUI or cmdline torrent software:

* [rtorrent](https://rtorrent.net/)

## The setup recipe

While I work out helpful setup scripts, this is the basic setup flow:

* start with Alpine install
  * use BIG (but unallocaed until used) primary (or secondary, if you like separation) disk for storage of seeding files
  * install Alpine 3.25.1 (or latest)
    * https://alpinelinux.org/downloads/
    * login as `root` (no password)
    * use `setup_alpine` to install from ISO to disk
    * make sure you set a password
  * edit /etc/apk/repositories to uncomment the community repo
    * this is needed for the `rtorrent`, `mktorrent`, and `aria2` packages
  * 'eject'/disconnect the ISO image
  * `poweroff`
  * start back up so that it is now running off the hard drive
  * set network to bridged
* install the necessary packages
  * `apk add wireguard-tools`
  * `apk add ip6tables`
  * `apk add curl`
  * `apk add rtorrent`
  * `apk add mktorrent`
  * `apk add aria2`
* if you want to change your default shell to bash (which mas more features than the defau;t `sh`)
  * `apk add shadow`
  * `chsh -s /bin/bash`
* setup config files
  * download AirVPN config file from your AirVPN account
    * filename will be something like `AirVPN_<country>_<protocol>....conf`
    * symlink a new filename that includes the network interface you want connecting to VPN via
      * e.g. `ln -s AirVPN_Germany_UDP.conf eth0-wg.conf`
  * download AirVPN config files (e.g. eth0-wg.conf)
  * copy over the files you wish to torrent into a local directory
  * create a new torrent file for these files using `mktorrent`
    * e.g. `mktorrent -a udp://tracker.publictracker.xyz:6969/announce,udp://tracker.opentrackr.org:1337/announce,udp://open.tracker.cl:1337/announce,udp://open.demonii.com:1337/announce,udp://tracker.wildkat.net:6969/announce,http://tracker.opentrackr.org:1337/announce -c "<human-friendly title of your torrent>" -n <the name for your new .torrent file> <local directory where you put the files you want to torrent>`
    * this will create a new `.torrent` file representing your data
  * download example [rtorrent.rc](https://github.com/rakshasa/rtorrent/blob/master/doc/rtorrent.rc-example)
    * change name to .rtorrent.rc (e.g. `mv rtorrent-example.rc .rtorrent.rc`)
    * update basedir inside it (near the top) to be `/root/rtorrent`
  * since you will be seeding your files from this instance, create a symbolic link in the rtorrent `watch/download` directory back to your source file directory
    * e.g. `cd rtorrent/download && ln -s <name of your .torrent file, but leave off the .torrent> <directory of the your files>`
  * copy the `.torrent` file you created above into the `watch/start` rtorrent directory so that, upon launching the `rtorrent` application, it automatically starts seeding your files
    * e.g. `cp <torrent file>.torrent rtorrent/watch/start`

## The run recipe

Do the following to start seeding your files out to other torrents:

* start the VPN
  * e.g. `wg-quick up ./eth0-wg.conf`
    * if you get an error that says to run `resolvconf -u`, then do the following:
      * `resolvconf -u`
      * `echo 'nameserver 9.9.9.9' > /etc/resolv.conf`
      * `wg-quick up ./eth0-wg.conf`
  * verify IP is expected exit node
    * e.g. `curl -4 https://icanhazip.com`
  * set loop in background or other console to `curl -4 https://icanhazip.com` once a minute
    * e.g. `while [ 1 ]; do curl -f https://icanhazip.com`; sleep 60; done`
* start rtorrent
  * e.g. `rtorrent`

## Sharing is caring

To share your torrent with the world, other folks will need to find your .torrent file or a magnet link that represents your torrent. Magnet links are popular these days and easy to post online. You can create a magnet link of your torrent using `aria2c`:

* `aria2c --show-files <torrent file>.torrent`

The above command outputs a bunch of information, look for the line that says `Magnet URI: ` and copy everything from the `magnet:?` to the end of the line, and that the magnet link! Many popular torrent clients will allow users to paste in a magnet link to start leeching a torrent, ezpz.

## The stop recipe

To stop seeding your files, do the following:

* stop `rtorrent`
  * **IMPORTANT** DO THIS STEP FIRST
  * simply `CTRL-C` in the `rtorrent` window/console
* verify `rtorrent` shuts down
* stop the VPN
  * e.g. `wg-quick down ./eth0-wg.conf`
