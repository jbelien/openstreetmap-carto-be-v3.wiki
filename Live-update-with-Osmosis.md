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

    ./bin/osmosis --read-replication-interval-init workingDirectory=./.osmosis

    cd ./osmosis
    wget http://download.geofabrik.de/europe/belgium-updates/state.txt
    cd ..

# Usage

    ./bin/osmosis --read-replication-interval workingDirectory=./.osmosis --simplify-change --write-xml-change changes.osc.gz 