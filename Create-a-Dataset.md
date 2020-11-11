## Collect Data
Using a depth camera, such as Kinect or Intel Realsense, collect your pointcloud data.

This data should be uniquely identifiable, preferably with the animal (or name) followed by the date and time.
For example: ANIMAL_YYYYMMDD_HHMMSS, where YYYY:Year, MM:Month, DD:Day, HH:Hour(24), MM(Minute), even SS if you want Seconds.

Metadata describing the data should also be present for each dataset. This should include the camera used and it's current settings, as well as a description about the data and it's targets. 

A Metadata standard instructions will be developed at a later time.


## Label the data
As mentioned, this data should exist uniquely within a folder where a Metadata describes the data.

This data will be loaded into a tool and segmented. Depending on the software you use, this will work in different ways. This will use a manual method since most segmentation software costs money. [Cloud Compare](https://www.danielgm.net/cc/) is the tool of choice (and may very well change). 

1. Here, we will use the segment tool (Scissors) on the data.
2. **Left click to start**, and continue to left click until you have the data you want, then **Right Click to finish**.
3. Click **Segment In** to keep the section, and click the **Green Checkmark** to apply the segment.
4. Rename the segment to the part you wish it to be labelled. For parts that exist multiple times, mark it by a Left_{Partname} or Right_{Partname}, or {Partname}_1, {Partname}_2 ... {Partname}_3 if there is many. This will be handled by extracting {Partname} from the filename and using that as the label. 

5. Save and organize the files. A folder structure should exist like this:

![]()

Repeat for most of your data. Try to choose data which is not exactly the same, such as an image taken 1s apart if the animal never moved.

