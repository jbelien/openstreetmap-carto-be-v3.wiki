# Install a tileserver on Ubuntu 17.04

## Requirements

* Server with at least 4Go RAM
* Ubuntu 16.04 (obviously)

Just to be sure everything is up to date :

    sudo apt update
    sudo apt upgrade

And restart your server :

    sudo shutdown -r now

## Installation

### Install required softwares

    sudo apt install libboost-all-dev git-core tar unzip wget bzip2 build-essential autoconf libtool libxml2-dev \
      libgeos-dev libgeos++-dev libpq-dev libbz2-dev libproj-dev munin-node munin libprotobuf-c-dev \
      protobuf-c-compiler libfreetype6-dev libpng-dev libtiff5-dev libicu-dev libgdal-dev libcairo2-dev \
      libcairomm-1.0-dev apache2 apache2-dev libagg-dev ttf-unifont lua5.3 liblua5.3-dev libgeotiff-epsg \
      python-yaml

### Install PostgreSQL

    sudo add-apt-repository 'deb http://apt.postgresql.org/pub/repos/apt/ zesty-pgdg main'
    wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
    sudo apt update
    sudo apt install postgresql-9.6 postgresql-9.6-postgis-2.4

### Install Node.js & CartoCSS

    curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
    sudo apt install nodejs
    sudo npm install -g carto

### Install fonts

    sudo apt install fonts-noto-cjk fonts-noto-hinted fonts-noto-unhinted ttf-unifont

### Create and set up a database
