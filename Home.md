# Welcome to the RASPViewer wiki!

RASPViewer is derived from the work by the late [Paul Scorer](https://www.theguardian.com/science/2018/dec/16/paul-scorer-obituary), still in production at [https://rasp.stratus.org.uk/](https://rasp.stratus.org.uk/).

This viewer has been rewritten to use the [Leaflet API](https://github.com/Leaflet/Leaflet) to replace the Google Maps API (too costly for a popular site due to Google's changed business model for their Maps API).

Other improvements/additions/modifications are (in random order):
* An **Animation** button to fast forward the **Time** parameter, resulting in 'animated' overlays
* removed the **Archive** feature (hosted disk space is too expensive)
* removed the SkewT/XBL plot feature (too complex to setup on a VPS, seems to be broken on the UK site as well)
* Added Dutch, Belgium and (reduced) German airspaces
* Added Dutch, Belgium and German waypoints, airports only (to avoid clutter)
* Added stylesheets
* Added Next and Previous Day buttons
* Renamed from RASPtableGM to RASPViewer
* Added [https://stamen.com/work/maps-stamen-com/](https://stamen.com/work/maps-stamen-com/) "toner" and "terrain" overlays
* Added a self hosted Open Street Map overlay
* GUI improvements for mobile devices ([side-barv2](https://github.com/Turbo87/sidebar-v2) added)
