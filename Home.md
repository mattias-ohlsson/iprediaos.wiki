Welcome to the iprediaos wiki!

# Release #

## Signing ##

### ISO ###

#### Sign ISO checksums ####

Single file: 

    gpg --clearsign --digest-algo SHA256 #file#-CHECKSUM

Multiple files:

    for i in $( ls *-CHECKSUM ); do gpg --clearsign --digest-algo SHA256 $i ; done

## Torrent ##

### Create torrents ###

#### Ipredia Tracker

    mktorrent -a 'http://torrent.ipredia.org/announce' --comment="IprediaOS - ipredia.org" IprediaOS-[ver]-[arch]-Live-[type]-[lang]

... or (create *.torrent for every IprediaOS folder): 

    ls | grep IprediaOS | xargs -L 1 mktorrent -a 'http://torrent.ipredia.org/announce' --comment="IprediaOS - ipredia.org"

#### Backup tracker example
    mktorrent -a 'udp://tracker1:80' -a 'udp://tracker2:80' -a 'udp://tracker3:80' -a 'udp://tracker4:80' --comment="IprediaOS - ipredia.org" IprediaOS-[ver]-[arch]-Live-[type]-[lang]

# Dev #

## Mirror upstream

### Rawhide

    mkdir -p /var/www/html/pub/fedora/linux/development/rawhide/i386/os/Packages/
    rsync -vaH --numeric-ids --delete --delete-after --delay-updates rsync://mirrors.kernel.org/fedora-enchilada/linux/development/rawhide/i386/os/Packages/ /var/www/html/pub/fedora/linux/development/rawhide/i386/os/Packages/

## Packaging ##

### Preparing your system ###

[fedoraproject.org/wiki/How_to_create_an_RPM_package#Preparing_your_system](http://fedoraproject.org/wiki/How_to_create_an_RPM_package#Preparing_your_system)

Create only source packages (`rpmbuild -bs SPECS/foobar.spec`). 

## Mock ##

### Preparing your system ###

[fedoraproject.org/wiki/Projects/Mock#Setup](http://fedoraproject.org/wiki/Projects/Mock#Setup)

#### Create config for IprediaOS ####

Copy fedora-17-i386 and rebrand for iprediaos:

    su -
    cp /etc/mock/fedora-17-i386.cfg /etc/mock/iprediaos-1-i386.cfg
    echo "config_opts['macros']['%dist'] = '.ipos1'" >> /etc/mock/iprediaos-1-i386.cfg

    # Change config_opts['root']
    sed -i "s:['root'] = 'fedora-17-i386':['root'] = 'iprediaos-1-i386':g" /etc/mock/iprediaos-1-i386.cfg

Add iprediaos repo to config file # repo section

    su -c 'vi /etc/mock/iprediaos-1-i386.cfg'
    [iprediaos]
    name=iprediaos
    failovermethod=priority
    baseurl=http://download.ipredia.org/pub/iprediaos/linux/releases/1/Everything/i386/os/

### Build from source rpm ###

Example: 

     mock -r iprediaos-1-i386 rebuild SRPMS/*.rpm --resultdir=iprediaos-repo/i386/

### TODO: Build from spec ###

Example: 

    mock --spec /path/to/spec

## Infrastructure

### BitTorrent Tracker

#### URL

http://torrent.ipredia.org/announce

#### Software 

Bitstorm http://stormhub.org/tracker/

##### Install

Fake scrape:

    touch scrape

Install tracker:

    mkdir announce
    cd announce/
    wget http://stormhub.org/tracker/source.txt
    mv source.txt index.php
    # Change db path
    sed -i 's|/dev/shm/Bittorrent.Peers|peers.db|g' index.php
    # Add support for reverse proxy
    sed -i 's|REMOTE_ADDR|HTTP_X_FORWARDED_FOR|g' index.php
    # Redirect to main torrent page
    sed -i 's|./ui.php|http://torrent.ipredia.org|g' index.php