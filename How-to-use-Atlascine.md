Atlascine presents maps as interactive, time-based, multimedia environments called *cinemaps*. Atlascine cinemaps contain proportional cartographic symbols which animate along the timeline of a piece of audio or video media, and which are also appear as annotations in the transcript of said media.

## Layer Selector ![image](https://user-images.githubusercontent.com/4475249/173911074-6e2f56d2-4896-45ac-bce4-7232b95057c3.png)

| |  |  |
|---|---|---|
| **Overlays** |This menu enables users to show/hide cartographic geometries, including *rings* and *links*. ***Rings*** represent geotagged text segments and have a thickness proportional to the length of time associated with that text segment. Ring thickness can be modified in the **Settings** window. ***Solid Links*** connect the rings based on the order they appear in the story. For instance, if a segment of text is tagged with the place “Montreal” and the next tagged segment is tagged with “Riga”, a link (i.e., a line) will automatically be generated between Montreal and Riga. In other words, the links show the connections between places in the story line. ***Dotted Links*** represent connections between rings based on their association to the same text segment. For example, if "Montreal" and "Riga" are both place tags associated with the same text segment, a dotted link will appear between them. All links are dependent on their rings, so they cannot be rendered without them.|Atlas maintainers [can set which overlays appear by default](https://github.com/geomedialab/atlascine/wiki/Managing-an-atlas-in-Atlascine#configure-map-settings).|
| **Background maps** |Choose the most relevant background map among a selection of open-source options.|Atlas maintainers [can set the default basemap](https://github.com/geomedialab/atlascine/wiki/Managing-an-atlas-in-Atlascine#set-default-basemap).|

## Map Settings ![image](https://user-images.githubusercontent.com/4475249/173911239-81d46392-6e15-48ff-8a9a-5bb811569c52.png)

| |  |
|---|---|
| **Auto-Recenter Map** | When selected, the map recenters automatically whenever the story encounters a new place tag, giving the impression that the map moves with the story. This function involves two dimensions: the geographic location (xy coordinates) and the zoom level. By default, the zoom level at which the map is recentered is 10 (on a scale of 1 to 22 with 1 showing the entire world and 22, a few square meters). However, atlas contributors can also [define any place's zoom level](https://github.com/geomedialab/atlascine/wiki/Creating-Content-in-Atlascine#what-is-zoomscale). |
| **Animate** | The user can choose to add animation to the above-described auto-recenter feature to increase the impression of dynamic movement and displacement. |
| **Display images** | An image can also be associated to a segment of text. Atlas contributors can [upload and associate images](https://github.com/geomedialab/atlascine/wiki/Creating-Content-in-Atlascine#tagging-media) to segments of text, but the map user can choose to display or hide the attached images with this option. |
| **Zoom Threshold** | When activated, place geometries (rings and any connected links) will disappear when the user zooms to a greater zoom level than that place's [zoom attribute](https://github.com/geomedialab/atlascine/wiki/Creating-Content-in-Atlascine#what-is-zoomscale). For instance, when a user zooms to a neighbourhood that has a zoom level of 18, it may not be relevant to also show data associated with the centroid of an entire country whose zoom level is 6. |
| **Cluster Symbols** | Activate or deactivate ring clustering at different zoom levels. |

Note that the [defaults for each of the above-described parameters](https://github.com/geomedialab/atlascine/wiki/Managing-an-atlas-in-Atlascine#configure-map-settings) can be set by atlas maintainers.

## Transcript

The transcript pane on the right side of the viewframe displays the text of the story. Content contributors can **right-click** any text segment to view and modify **Annotations**, **Themes** or **Settings**.

### [Annotations](https://github.com/geomedialab/atlascine/wiki/Creating-Content-in-Atlascine#annotations)

### [Themes](https://github.com/geomedialab/atlascine/wiki/Creating-Content-in-Atlascine#theme-styling-and-grouping)

### Settings

- **Ring Thickness** can take a number as input to adjust the thickness of the rings that appear on the map
- **Default Place Zoom Level** determines the default zoom level that the map pans and zooms to when playing a cinemap.
- **Initial Map View** determines the bounding box or geographic area that the map will be set to when initiated
- **Export cinemap as JSON** allows users to export the cinemap annotations as a geographic data file that can be used in GIS software.

## Legend

The user can hide or show any themes that appear in the interactive legend. One important feature of Atlascine is that multiple tags can be associated to the same story segment, but only one color is associated to each ring and this color is defined by the last tag that appear in the list of tags. This structure explains why certain rings might appear in a different color than what the legend suggest.

## Graph timeline

This feature shows the temporal distribution of tags throughout the story. Displaying or hiding certain themes can be done by deselecting them in the legend. Each bar in the graph timeline is interactive and can be clicked on to navigate within a story. The graph timeline can be hidden and displayed by clicking on the small arrow located at the top right of the legend.