## Shivaji Patil

Computer vision engineer in St. John's, NL. I turn imagery (video, radar, lidar) into geometry,
and I check the results against tests I commit to git before the first run, so the history
shows the rule came first.

### [Walkthrough Search](https://github.com/shivaji-patil/walkthrough-search) · [live viewer](https://shivaji-patil.github.io/walkthrough-search/)
Indoor walkthrough video → camera path, sparse 3D map and text search ("a whiteboard") that pins
each hit to where it was taken. Scored against motion-capture ground truth: 3 of 5 sequences pass
a rule set in advance (ATE 0.8–3.2 cm); the failures are reported with their cause.
*COLMAP / pycolmap · CLIP · ONNX Runtime · three.js*

### [Harbour Twin](https://github.com/shivaji-patil/harbour-twin) · [live viewer](https://harbour-twin.netlify.app)
A 3D twin of Vancouver Harbour from public data: lidar buildings as 3D Tiles, AIS traffic
cross-checked with Sentinel-1 radar, tides and a flood planner. Its datum audit found PROJ's
default transform off by 0.30 m in Vancouver and 1.05 m in St. John's; that is now a regression test.
*PROJ · 3D Tiles · CesiumJS · DuckDB · STAC*

### [Maritime Target Correlation](https://github.com/shivaji-patil/maritime-target-correlation) · [demo](https://shivaji-patil.github.io/sar-ship-detection-demo/)
Ship detection in Sentinel-1 radar, checked against AIS. On a locked test of 36 passes fixed before
any data was fetched, it finds 94% of ships 50 m or longer. Six further tests were pre-registered
and scored once; a learned detector that failed its promotion gate stayed out of production.
*CFAR · PyTorch · MLflow · Sentinel-1*
