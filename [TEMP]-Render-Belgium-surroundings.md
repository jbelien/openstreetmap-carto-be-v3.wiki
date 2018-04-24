# Install `osmosis`

```
sudo apt-get install default-jre

wget https://bretth.dev.openstreetmap.org/osmosis-build/osmosis-latest.tgz
mkdir osmosis
mv osmosis-latest.tgz osmosis
cd osmosis
tar xvfz osmosis-latest.tgz
rm osmosis-latest.tgz
chmod a+x bin/osmosis
```

# Download data

```
wget https://download.geofabrik.de/europe/belgium-latest.osm.pbf
wget https://download.geofabrik.de/europe/luxembourg-latest.osm.pbf
wget https://download.geofabrik.de/europe/netherlands-latest.osm.pbf

wget https://download.geofabrik.de/europe/france/champagne-ardenne-latest.osm.pbf
wget https://download.geofabrik.de/europe/france/lorraine-latest.osm.pbf
wget https://download.geofabrik.de/europe/france/nord-pas-de-calais-latest.osm.pbf
wget https://download.geofabrik.de/europe/france/picardie-latest.osm.pbf

wget https://download.geofabrik.de/europe/germany/nordrhein-westfalen-latest.osm.pbf
wget https://download.geofabrik.de/europe/germany/rheinland-pfalz-latest.osm.pbf
```

# Merge data

```
bin/osmosis --rbf luxembourg-latest.osm.pbf --rbf netherlands-latest.osm.pbf --rbf belgium-latest.osm.pbf --merge --merge --wb benelux-merged.osm.pbf
bin/osmosis --rbf champagne-ardenne-latest.osm.pbf --rbf lorraine-latest.osm.pbf --rbf nord-pas-de-calais-latest.osm.pbf --rbf picardie-latest.osm.pbf --merge --merge --merge --wb france-merged.osm.pbf
bin/osmosis --rbf nordrhein-westfalen-latest.osm.pbf --rbf rheinland-latest.osm.pbf --merge --wb germany-merged.osm.pbf

bin/osmosis --rbf france-merged.osm.pbf --rbf germany-merged.osm.pbf --rbf benelux-merged.osm.pbf --merge --merge --wb merged.osm.pbf
```

# Import

```
osm2pgsql --database gis --slim --cache 23040 --number-processes 8 --multi-geometry --hstore \
  --style ~/src/openstreetmap-carto-be/openstreetmap-carto.style \
  --tag-transform-script ~/src/openstreetmap-carto-be/openstreetmap-carto.lua \
  --create ~/data/merged.osm.pbf
```