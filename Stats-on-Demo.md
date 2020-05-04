## Stats

This demo uses the Recap sample pointcloud set.

### Points
According to the  `./scan-data/cloud.js` file,

- total points: 8,772,682 
- octree structure, with 3 levels 
  - using option `-l 2` in potreeconverter.exe (https://github.com/wallabyway/forge-pointcloud-with-revit/wiki)

See https://wallabyway.github.io/forge-pointcloud-with-revit/scan-data/cloud.js for details

### Renderer

According to the PotreeExtension.js#L61-L68

https://github.com/wallabyway/forge-pointcloud-with-revit/blob/76de9c2c161c9c1c954759a73762be330ca45880/docs/js/potree/PotreeExtension.js#L61-L68

- only 750k points are rendered by three.js based on camera position (what's visible)

```
pointcloud.pointBudget:750000;
material.size = 11;
_useEDL = false;
Potree.PointColorType.RGB;
Potree.PointSizeType.FIXED;
Potree.PointShape.SQUARE;
```