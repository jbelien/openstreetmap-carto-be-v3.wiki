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

## Download changes

    mkdir ./live/$(date +%Y%m%d)
    ./bin/osmosis --read-replication-interval workingDirectory=./live --simplify-change --write-xml-change ./live/$(date +%Y%m%d)/changes.osc.gz 

## Apply changes to database

    osm2pgsql --database gis --slim --cache 2500 --number-processes 2 --multi-geometry --hstore \
      --style ~/openstreetmap-carto-be/openstreetmap-carto.style \
      --append ./live/$(date +%Y%m%d)/changes.osc.gz \
      --expire-tiles 7-15 --expire-output ./live/$(date +%Y%m%d)/expire.list

## Render tiles that need to be updated

    cat ./live/$(date +%Y%m%d)/expire.list | ~/src/mod_tile/render_expired --num-threads=2 --map=osmbe --min-zoom=10 > /dev/null

# References

- <http://wiki.openstreetmap.org/wiki/Osmosis>
- <http://wiki.openstreetmap.org/wiki/HowTo_minutely_hstore>
- <http://wiki.openstreetmap.org/wiki/Tile_expire_methods>