# Intro
Historical Preservation site, combining a recap-pro scan and Revit model.  Run by 'University of Roma'

### Processing Recap

#### Manual process:
Bjoernar Markussen
May 31, 2017 11:42 PM
Is it possible to move and rotate the point cloud (not the model) manually, after importing into TC?
 
...in a workflow like this:
Scan at site -> Import to Autodesk ReCap -> Processing scan -> Export to LAS / XYZ -> Import to Potree -> Import to TC -> Manually move / rotate into position
 
Reason is that we do not want to use global position because model is not on correct position (and don't want to spend time on correct positioning), and expect model and scan to be placed at different location, and no need for 100% accurate placement.
 
Regards Bjørnar


#### Automatic process

https://github.com/wallabyway/forge-point-cloud-cli

```

C:\PotreeConverter_1.7PRE_2019.11.10_windows_x64>PotreeConverter.exe test.pts -l 2 -o output7 --output-format LAZ -p testlaz
== params ==
source[0]:              test.pts
outdir:                 output7
spacing:                0
diagonal-fraction:      200
levels:                 2
format:
scale:                  0
pageName:               testlaz
projection:

processing following attributes:
POSITION_CARTESIAN
RGBA

using format: 'xyzsrgb'
some lines may be skipped because they do not match the given format: 'xyzsrgb'
AABB: {
        "min": [-10.221180, -5.240260, -0.042070],
        "max": [3.508920, 2.946650, 5.453960],
        "size": [13.730100, 8.186910, 5.496030]
}

cubicAABB: {
        "min": [-10.221180, -5.240260, -0.042070],
        "max": [3.508920, 8.489840, 13.688030],
        "size": [13.730100, 13.730100, 13.730100]
}

total number of points: 8,772,682
spacing calculated from diagonal: 0.118906
Source directory C:\PotreeConverter_1.7PRE_2019.11.10_windows_x64\resources\page_template does not exist or is not a directory.
READING:  test.pts
using format: 'xyzsrgb'
some lines may be skipped because they do not match the given format: 'xyzsrgb'
INDEXING: 1,000,000 of 8,772,682 processed (11%); 276,188 written; 45.732 seconds passed
INDEXING: 2,000,000 of 8,772,682 processed (22%); 429,323 written; 48.439 seconds passed
INDEXING: 3,000,000 of 8,772,682 processed (34%); 493,874 written; 51.094 seconds passed
INDEXING: 4,000,000 of 8,772,682 processed (45%); 521,911 written; 53.747 seconds passed
INDEXING: 5,000,000 of 8,772,682 processed (56%); 601,529 written; 56.366 seconds passed
INDEXING: 6,000,000 of 8,772,682 processed (68%); 663,313 written; 58.991 seconds passed
INDEXING: 7,000,000 of 8,772,682 processed (79%); 686,538 written; 61.6 seconds passed
INDEXING: 8,000,000 of 8,772,682 processed (91%); 703,057 written; 64.206 seconds passed
closing writer

conversion finished
8,772,682 points were processed and 716,031 points ( 8.16205% ) were written to the output.
duration: 66.661s

```

### Google maps:

![Screen Shot 2020-05-02 at 9 23 04 AM](https://user-images.githubusercontent.com/440241/80891509-48e32a80-8c79-11ea-88c3-ff1851062aa2.jpg)

https://www.google.com/maps/place/Isma/@41.8926402,12.4883562,49a,35y,73.76h,56.68t/data=!3m1!1e3!4m8!1m2!2m1!1spalazzo+silvestri+rivaldi+-+22+luglio!3m4!1s0x132f6050061bb02d:0x4ad5c72a3692933!8m2!3d41.8927688!4d12.4893375

<img width="1345" alt="concept-app" src="https://user-images.githubusercontent.com/440241/80891511-4bde1b00-8c79-11ea-967a-4f56acb6d2c3.png">

![IMG_20190722_123836 (1)](https://user-images.githubusercontent.com/440241/80891508-454fa380-8c79-11ea-9af4-4c58e35d4096.jpg)

