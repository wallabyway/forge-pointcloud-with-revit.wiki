# Converting RCP to Potree

## Automated Pipeline

combining  [Recap SDK](https://www.dropbox.com/s/zzj6ofzem0etxep/ReCapSDK_v21.0.0.zip?dl=0)
with [PotreeConverter.exe](https://github.com/potree/PotreeConverter/releases/tag/1.7)
into a single converter, like this diagram:

> Code goes here: (any volunteers?) ;-)

![recap-sdk-potree](https://user-images.githubusercontent.com/440241/91340622-29728f00-e78d-11ea-9857-96e4b70ccf1a.jpg)






## Manually (using Recap Pro)

**Steps**
1. Load in .RCP file into Recap Pro
2. Click `Export` and export to test.pts file format
3. Run the following commandline ...

```
C:\PotreeConverter_1.7PRE_2019.11.10_windows_x64>PotreeConverter.exe test.pts -l 2 -o output7 -p output-potree
```

4. This will produce a folder `output-potree`
5. Modify the file `output-potree\cloud.js` and downgrade the parameters from v1.8 to v1.7
6. Make the Potree extension load your cloud.js file
 

### Notes

- I can export out LAZ format (which shows good compression), but the potree v1.8 format isn't compatible with potree viewer (v1.7), the RBGA attributes are not there, and no points are rendered, yet the laz files are loading in the network console.
 

### Reference info:

```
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

