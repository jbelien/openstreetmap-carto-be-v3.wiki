```
Usage: render_list [OPTION] ...
 -a, --all render all tiles in given zoom level range instead of reading from STDIN
 -f, --force render tiles even if they seem current
 -m, --map=MAP render tiles in this map (defaults to 'default')
 -l, --max-load=LOAD sleep if load is this high (defaults to 5)
 -s, --socket=SOCKET unix domain socket name for contacting renderd
 -n, --num-threads=N the number of parallel request threads (default 1)
 -t, --tile-dir tile cache directory (defaults to '/var/lib/mod_tile')
 -z, --min-zoom=ZOOM filter input to only render tiles greater or equal to this zoom level (default is 0)
 -Z, --max-zoom=ZOOM filter input to only render tiles less than or equal to this zoom level (default is 18)

 -x, --min-x=X minimum X tile coordinate
 -X, --max-x=X maximum X tile coordinate
 -y, --min-y=Y minimum Y tile coordinate
 -Y, --max-y=Y maximum Y tile coordinate
```

# Belgium

Those coordinates came from <https://openlayers.org/en/latest/examples/canvas-tiles.html>. Be aware that to calculate the `y` for a standard XYZ tile coordinate, use `-y - 1`.

## osmbe
```
render_list -m osmbe -a -z  7 -Z  7 -x     64 -X     66 -y    42 -Y    43 -s /var/run/renderd/renderd.sock
render_list -m osmbe -a -z  8 -Z  8 -x    129 -X    132 -y    84 -Y    87 -s /var/run/renderd/renderd.sock
render_list -m osmbe -a -z  9 -Z  9 -x    258 -X    265 -y   169 -Y   175 -s /var/run/renderd/renderd.sock
render_list -m osmbe -a -z 10 -Z 10 -x    517 -X    531 -y   338 -Y   350 -s /var/run/renderd/renderd.sock
render_list -m osmbe -a -z 11 -Z 11 -x   1035 -X   1062 -y   676 -Y   701 -s /var/run/renderd/renderd.sock
render_list -m osmbe -a -z 12 -Z 12 -x   2070 -X   2125 -y  1353 -Y  1403 -s /var/run/renderd/renderd.sock
render_list -m osmbe -a -z 13 -Z 13 -x   4141 -X   4250 -y  2706 -Y  2807 -s /var/run/renderd/renderd.sock
render_list -m osmbe -a -z 14 -Z 14 -x   8282 -X   8501 -y  5412 -Y  5614 -s /var/run/renderd/renderd.sock
render_list -m osmbe -a -z 15 -Z 15 -x  16564 -X  17002 -y 10824 -Y 11228 -s /var/run/renderd/renderd.sock
render_list -m osmbe -a -z 16 -Z 16 -x  33129 -X  34004 -y 21649 -Y 22457 -s /var/run/renderd/renderd.sock
render_list -m osmbe -a -z 17 -Z 17 -x  66258 -X  68009 -y 43299 -Y 44915 -s /var/run/renderd/renderd.sock
render_list -m osmbe -a -z 18 -Z 18 -x 132516 -X 136019 -y 86599 -Y 89831 -s /var/run/renderd/renderd.sock
```

## osmbe-fr
```
render_list -m osmbe-fr -a -z  7 -Z  7 -x    64 -X    66 -y    42 -Y    43 -s /var/run/renderd/renderd.sock
render_list -m osmbe-fr -a -z  8 -Z  8 -x   129 -X   132 -y    84 -Y    87 -s /var/run/renderd/renderd.sock
render_list -m osmbe-fr -a -z  9 -Z  9 -x   258 -X   265 -y   169 -Y   174 -s /var/run/renderd/renderd.sock
render_list -m osmbe-fr -a -z 10 -Z 10 -x   517 -X   530 -y   338 -Y   349 -s /var/run/renderd/renderd.sock
render_list -m osmbe-fr -a -z 11 -Z 11 -x  1035 -X  1060 -y   676 -Y   699 -s /var/run/renderd/renderd.sock
render_list -m osmbe-fr -a -z 12 -Z 12 -x  2070 -X  2121 -y  1353 -Y  1399 -s /var/run/renderd/renderd.sock
render_list -m osmbe-fr -a -z 13 -Z 13 -x  4141 -X  4242 -y  2706 -Y  2798 -s /var/run/renderd/renderd.sock
render_list -m osmbe-fr -a -z 14 -Z 14 -x  8282 -X  8485 -y  5412 -Y  5596 -s /var/run/renderd/renderd.sock
render_list -m osmbe-fr -a -z 15 -Z 15 -x 16564 -X 16971 -y 10828 -Y 11192 -s /var/run/renderd/renderd.sock
render_list -m osmbe-fr -a -z 16 -Z 16 -x 33129 -X 33943 -y 21651 -Y 22385 -s /var/run/renderd/renderd.sock
```

## osmbe-nl
```
render_list -m osmbe-nl -a -z  7 -Z  7 -x    64 -X    66 -y    42 -Y    43 -s /var/run/renderd/renderd.sock
render_list -m osmbe-nl -a -z  8 -Z  8 -x   129 -X   132 -y    84 -Y    87 -s /var/run/renderd/renderd.sock
render_list -m osmbe-nl -a -z  9 -Z  9 -x   258 -X   265 -y   169 -Y   174 -s /var/run/renderd/renderd.sock
render_list -m osmbe-nl -a -z 10 -Z 10 -x   517 -X   530 -y   338 -Y   349 -s /var/run/renderd/renderd.sock
render_list -m osmbe-nl -a -z 11 -Z 11 -x  1035 -X  1060 -y   676 -Y   699 -s /var/run/renderd/renderd.sock
render_list -m osmbe-nl -a -z 12 -Z 12 -x  2070 -X  2121 -y  1353 -Y  1399 -s /var/run/renderd/renderd.sock
render_list -m osmbe-nl -a -z 13 -Z 13 -x  4141 -X  4242 -y  2706 -Y  2798 -s /var/run/renderd/renderd.sock
render_list -m osmbe-nl -a -z 14 -Z 14 -x  8282 -X  8485 -y  5412 -Y  5596 -s /var/run/renderd/renderd.sock
render_list -m osmbe-nl -a -z 15 -Z 15 -x 16564 -X 16971 -y 10828 -Y 11192 -s /var/run/renderd/renderd.sock
render_list -m osmbe-nl -a -z 16 -Z 16 -x 33129 -X 33943 -y 21651 -Y 22385 -s /var/run/renderd/renderd.sock
```

## osmbe-de
```
render_list -m osmbe-de -a -z  7 -Z  7 -x    64 -X    66 -y    42 -Y    43 -s /var/run/renderd/renderd.sock
render_list -m osmbe-de -a -z  8 -Z  8 -x   129 -X   132 -y    84 -Y    87 -s /var/run/renderd/renderd.sock
render_list -m osmbe-de -a -z  9 -Z  9 -x   258 -X   265 -y   169 -Y   174 -s /var/run/renderd/renderd.sock
render_list -m osmbe-de -a -z 10 -Z 10 -x   517 -X   530 -y   338 -Y   349 -s /var/run/renderd/renderd.sock
render_list -m osmbe-de -a -z 11 -Z 11 -x  1035 -X  1060 -y   676 -Y   699 -s /var/run/renderd/renderd.sock
render_list -m osmbe-de -a -z 12 -Z 12 -x  2070 -X  2121 -y  1353 -Y  1399 -s /var/run/renderd/renderd.sock
render_list -m osmbe-de -a -z 13 -Z 13 -x  4141 -X  4242 -y  2706 -Y  2798 -s /var/run/renderd/renderd.sock
render_list -m osmbe-de -a -z 14 -Z 14 -x  8282 -X  8485 -y  5412 -Y  5596 -s /var/run/renderd/renderd.sock
render_list -m osmbe-de -a -z 15 -Z 15 -x 16564 -X 16971 -y 10828 -Y 11192 -s /var/run/renderd/renderd.sock
render_list -m osmbe-de -a -z 16 -Z 16 -x 33129 -X 33943 -y 21651 -Y 22385 -s /var/run/renderd/renderd.sock
```

