# Install

## Java

    sudo apt install openjdk-9-jre

## Osmosis

    mkdir ~/src/osmosis && cd ~/src/osmosis
    wget http://bretth.dev.openstreetmap.org/osmosis-build/osmosis-latest.tgz
    tar xvfz osmosis-latest.tgz
    rm osmosis-latest.tgz
    chmod a+x bin/osmosis

# Configuration

Create a `configuration.txt` file in `~/src/osmosis` :

    # The URL of the directory containing change files.
    baseUrl=https://planet.openstreetmap.org/replication/minute

    # The length of an extraction interval in seconds (3600 = 1 hour).
    intervalLength=60

    # Defines the maximum time interval in seconds to download in a single invocation.
    # Setting to 0 disables this feature.
    maxInterval = 3600

# Usage
