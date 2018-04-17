The purpose to this server is to render tiles. The tiles for https://tile.osm.be/ are streamed by [another server](https://github.com/jbelien/openstreetmap-carto-be/wiki/Install-Streaming-(Ubuntu-16.04)).

# Requirements

* Server with at least 30Go RAM
* Server with at least 8 CPU or vCPU
* Ubuntu 16.04 (obviously)

# Update operating system

Just to be sure everything is up to date :

    sudo apt-get update
    sudo apt-get dist-upgrade

And restart your server :

    sudo reboot

# Install

## Install required softwares and libraries

    sudo apt-get install tar unzip wget bzip2 build-essential autoconf protobuf-c-compiler make cmake g++ \
                         libboost-all-dev libgeos-dev libgeos++-dev libpq-dev libbz2-dev libproj-dev libprotobuf-c0-dev \
                         libxml2-dev libfreetype6-dev libpng12-dev libtiff5-dev libicu-dev libgdal-dev libcairo-dev \
                         libtool libcairomm-1.0-dev libagg-dev libgeotiff-epsg libboost-dev libboost-system-dev \
                         libboost-filesystem-dev libexpat1-dev zlib1g-dev\
                         lua5.3 liblua5.3-dev \
                         apache2 apache2-dev \
                         munin \
                         fonts-noto-cjk fonts-noto-hinted fonts-noto-unhinted fonts-hanazono ttf-unifont \
                         gdal-bin libgdal1-dev \
                         libmapnik-dev mapnik-utils python-mapnik \
                         python-yaml

## Install PostgreSQL & PostGIS

    sudo add-apt-repository 'deb http://apt.postgresql.org/pub/repos/apt/ xenial-pgdg main'
    wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
    sudo apt-get update
    sudo apt-get install -y postgresql-10 postgresql-10-postgis-2.4

## Install NodeJS & CartoCSS (Mapnik Stylesheet Compiler)

    curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
    sudo apt-get install -y nodejs
    sudo npm install -g carto

## Create database

    sudo -u postgres createuser -s $USER
    createdb gis
    psql -d gis -c 'CREATE EXTENSION postgis; CREATE EXTENSION hstore;'

## Install `osm2pgsql`

    git clone git://github.com/openstreetmap/osm2pgsql.git
    cd osm2pgsql
    mkdir build && cd build
    cmake ..
    make
    sudo make install

## Install `mod_tile`

    git clone git://github.com/SomeoneElseOSM/mod_tile.git
    cd mod_tile
    ./autogen.sh
    ./configure
    make
    sudo make install
    sudo make install-mod_tile
    sudo ldconfig

