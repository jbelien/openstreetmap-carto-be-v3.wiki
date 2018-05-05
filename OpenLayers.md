# Example

Click [here](https://gist.run/?id=73075d6f4583510e4d227921764dddc5) to see it working.

# Code

    var attribution = new ol.control.Attribution({
      collapsible: false
    });
    var map = new ol.Map({
      controls: ol.control.defaults({attribution: false}).extend([attribution]),
      layers: [
        new ol.layer.Tile({
          source: new ol.source.OSM({
            // Use `osmbe-fr` or `osmbe-nl` instead of `osmbe` if you want unilingual version of the baselayer.
            url: "https://tile.openstreetmap.be/osmbe/{z}/{x}/{y}.png",
            attributions: [ ol.source.OSM.ATTRIBUTION, "Tiles courtesy of <a href=\"https://geo6.be/\">GEO-6</a>" ],
            maxZoom: 18
          })
        })
      ],
      target: "map",
      view: new ol.View({
        center: [0, 0],
        maxZoom: 18,
        zoom: 2
      })
    });

Just replace `osmbe` by `osmbe-fr`, `osmbe-nl` or `osmbe-de` to render localized baselayer.
