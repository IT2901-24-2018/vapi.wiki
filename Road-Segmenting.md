> This page will contain an explanation of the logic behind road segmentation, as well as some explanation of the nvdb API stuff

It is necessary to provide client info in order to access the NVDB API. The example-clientinfo.json is an example file that contains a template of what this info should look like. This file should be local, and the user can define the name of the file on their own. 

The road segmentation is mainly done in the "road_segmenter.py" file, which imports functions from "road_fetcher.py", in turn importing functions from "nvdbapi.py" and "nvdb_to_geojson.py" (which were not written by us). 

In road_segmenter.py, an empty list is created. The segmenter loops through the road network in geojson format collected through "vegnet_to_geojson", which imports the road network and filters out the relevant roads given by the variables "kommune" and "vegreferanse". For each road, the segmenter checks if the road needs to be segmented, meaning the length of the road exceeds the set limit. In that case, it calls "split_segment".

The split_segment function goes through the list of coordinates of the road, and splits it up at the coordinate where the road exceeds the limit. If the new segment after splitting is also exceeding the limit, then the function recursively calls itself on the new segment, but only if the segment has at least 2 GPS points. Otherwise it returns the unsegmented roads. 

> There is a bug here where the segmenter still sends in segments with one or less coordinate. Not all segments with coordinates fewer or the same as 2 are rejected. 

After segmenting, each segment is appended to the empty list created earlier, and returned. 

> Some explanations of NVDBapi are missing here