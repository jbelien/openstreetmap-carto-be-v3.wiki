# Install

## Java

    sudo apt install openjdk-9-jre

## Osmosis

    mkdir ~/src/osmosis && cd ~/src/osmosis
    wget http://bretth.dev.openstreetmap.org/osmosis-build/osmosis-latest.tgz
    tar xvfz osmosis-latest.tgz
    rm osmosis-latest.tgz
    chmod a+x ./bin/osmosis

# Configuration

    mkdir ./live

    ./bin/osmosis --read-replication-interval-init workingDirectory=./live

    cd ./live
    wget http://download.geofabrik.de/europe/belgium-updates/state.txt
    cd ..

Edit `~/src/osmosis/live/configuration` file :  

Replace `http://planet.openstreetmap.org/replication/minute` by `http://download.geofabrik.de/europe/belgium-update` for parameter `baseUrl`

# Usage

    ./bin/osmosis --read-replication-interval workingDirectory=./live --simplify-change --write-xml-change ./live/changes.osc.gz 