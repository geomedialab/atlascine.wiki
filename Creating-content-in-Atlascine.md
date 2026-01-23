The following is a walkthrough on how to quickly start creating content in Atlascine. This involves uploading media, geographic information, and annotating cinemaps. Creating content in Atlascine requires your user account to have [vetter or administrator rights](https://github.com/geomedialab/atlascine/wiki/Using-the-administrator-tools-page#user-roles).

You can also refer to [our series of video tutorials](https://www.youtube.com/playlist?list=PL1HEjNJ3DGFeu8XZFK-kCsHyj5lLUCDT-) to accompany the below instructions, which are available in English and French.

If you would like to try using a demo, you may follow the instructions below using our [demonstration Atlas](https://rs-atlascine.concordia.ca/demo/index.html).


## Overview

There are 4 major steps to getting started with content creation on Atlascine, all of which are described in detail on this page: 

1. 👥 [Create an account](#1-create-an-account)
2. 🗺️ [Create a cinemap](#2-create-a-cinemap-):
    * 🎞️/🔊 [Upload media](#21-upload-your-media-to-create-a-media-document)
    * 📜 [Upload subtitles](#22-upload-your-subtitles-to-link-a-subtitle-document-to-your-media)
3. ✏️ [Tag your cinemap](#3-tagging-and-mapping-your-cinemap)
4. 📍 [Create places](#4-creating-places)

---

## 1. Create an account

**Requirements**
   - An email address

**Instructions**
   - Click **LOGIN**
   - In the popup dialogue, click **Create a new user**
   - Enter your email address and click **Create User**
   - Click **OK**
   - You will receive an email from the Atlascine Nunaliit Server: Click the link provided in this email
   - Enter your display name in the _User Creation_ page, take note of the provided password and click **Create User**
   - Once redirected to the _Stories_ module, you should have been logged in. If not, then log in!

After account creation, you will not be able to modify, create or delete anything until you have requested those rights from an administrator. You can request that an atlas administrator grant you contributor rights to remove this limitation.

## 2. Create a cinemap

Creating a cinemap requires media and text. As such, there are two preliminary steps to creating a cinemap in Atlascine: (1) [upload some audio or video media](#21-upload-your-media-to-create-a-media-document) and (2) [upload some subtitles](#22-upload-your-subtitles-to-link-a-subtitle-document-to-your-media). If you prefer a video guide to doing this, click the link below.

[![How to create a cinemap](https://img.youtube.com/vi/z38Jy7koEuY/0.jpg)](https://www.youtube.com/watch?v=z38Jy7koEuY&list=PL1HEjNJ3DGFeu8XZFK-kCsHyj5lLUCDT-&index=3)

### 2.1 Upload your media to create a _media document_

**Requirements**
* A user account (logged in)
* A media file (video files must be smaller than 1 GB)

**Instructions**
* To upload a video (any format), audio (any, except M4A format), or image file (any format):
  * In the _Data/Editor_ module, click **Create Document**
  * In the popup dialogue, choose **Media** as your schema and click **OK**
  * Enter the name of your media document in the caption box
  * Click **Choose File** and browse your local machine for the media file of your choice
  * Click **SAVE** and click **OK** in the popup dialogue. Wait for the progress bar to complete (do not exit the page). Once the progress bar has completed, your media should be uploaded and will then begin processing in the background (you may exit the page). This process can take some time depending on the size of your media file. Once the processing has finished, and a thumbnail will appear, indicating your media is ready for use in the atlas.


### 2.2 Upload your subtitles to link a _subtitle document_ to your media

**Requirements**
* A user account (logged in)
* An [uploaded media document](#21-upload-your-media-to-create-a-media-document)
* A subtitle file in _.srt_ or _.vtt_ format associated to your media. Uploaded subtitle files must be encoded in *UTF-8* and meet their respective [formatting conventions](https://www.w3.org/wiki/VTT_Concepts) (e.g. timestamps must be in `HH:MM:SS.###`)
  * If you have a transcript for your video or audio media and you are searching for ways to quickly convert it into a subtitle file, you may want to follow our short tutorial videos on how to do this (highest accuracy at 10-20 minutes video length). Note that YouTube can also auto-transcribe from your media's audio, in cases where you have not made your own transcription...<br /><br />
[![How to create subtitles from a short video](https://img.youtube.com/vi/2vk5gvTrG9Y/0.jpg)](https://www.youtube.com/watch?v=2vk5gvTrG9Y&list=PL1HEjNJ3DGFeu8XZFK-kCsHyj5lLUCDT-&index=2)<br /><br />
  * If you are working with only text data (such as a novel or interview transcript) and do not have a media (audio or video) file, [see this wiki page](https://github.com/geomedialab/atlascine/wiki/Working-with-text-media)

**Instructions**
* In the _Data/Editor_ module, click **Create Document**
* In the popup dialogue, choose **Subtitle** as your schema and click **OK**
* Give your document a name and then select the language of your subtitle file in the Language field
* Select the media document you created in the Linked Media Document field
* Click on **Choose File** and select a subtitle file (".srt" or ".vtt") from your machine.
* Click **SAVE** and **OK** if you receive a popup dialogue.

> :exclamation: Note that you can attach multiple subtitle documents to a media document, providing your cinemaps with multilingual transcripts. Transcript language options will appear in a dropdown menu when viewing a cinemap in the *Stories* or *Themes* modules (the Subtitle document that was edited most recently will always appear at the top of this dropdown menu). For more on how to set up multilingual cinemaps, you may want to refer to [this tool](https://github.com/geomedialab/align-subtitles).

### 2.3 Create a _cinemap_ document

**Requirements**
* A user account (logged in)
* Uploaded and converted media document (see above)
* A subtitle document linked to your media document (see above)

**Instructions**
* In the _Data/Editor_ module, click **Create Document**
* In the popup dialogue, choose **Cinemap** as your schema and click **OK**
* In the right-hand pane, enter the following:
  * The name of your cinemap in the _Title_ box
  * A description for your cinemap in the _Description_ box
  * Whether or not you would like the cinemap to be public or not (if left unpublished, the cinemap won't be visible from the Stories or Themes module dropdown menus, but you will still be able to view and edit the cinemap using its exact URL).
  * In the _Media Document_ box, search for the video file you uploaded by typing in part of its name and select it
* Click **SAVE**
* Navigate to the _Stories_ module and your cinemap should be selectable from the top-right dropdown.

## 3. Tagging and mapping your cinemap

Once you have accomplished the above steps, you may begin to use Atlascine to annotate your cinemap. You can annotate with themes tags, place tags, images and notes.

[![Editing a cinemap](https://img.youtube.com/vi/KZqEzOF3gAQ/0.jpg)](https://www.youtube.com/watch?v=KZqEzOF3gAQ&list=PL1HEjNJ3DGFeu8XZFK-kCsHyj5lLUCDT-&index=5)

### Annotations

To annotate your cinemap:
* In the _Stories_ module, select your cinemap from the top-right dropdown.
* Select a transcript segment (i.e. a subtitle) from the right-hand transcript pane, right-click on it and click **Annotations** (you can also use "Shift-Click" to select multiple text segments for batch editing). In The annotations pane, you will see several types of annotations available to you:

**Theme tags**

* In the Annotations pane under **Theme Tags**, type in at least one theme tag and hit _Enter_. Click **SAVE**.
  * :exclamation: Note that theme tags are case-sensitive

**Place tags**

* In the Annotations pane under **Place Tags**, Type in at least one place tag and hit _Enter_.
  * :exclamation:Note that a place tag will only render as a map geometry if your atlas contains a [place document](#4-creating-places) with the same name.

You may modify the size of your map geometries by doing the following:
  * Select a transcript segment from the right-hand pane, right-click on it and click **Settings**
  * In the left-hand pane that appears, choose a ring thickness value between 0 and 5 (5 being the thickest), then click **SAVE**

**Image tags**

You can associate images to any story segment as long as it's also associated to a valid place document. By default, and unless [disabled by an atlas maintainer](https://github.com/geomedialab/atlascine/wiki/Managing-an-atlas-in-Atlascine#configure-map-settings) or [atlas user](https://github.com/geomedialab/atlascine/wiki/How-to-use-Atlascine#map-settings-), any attached image will automatically popup in the left pane when that story segment is in focus.

* In the Annotations pane, click **ADD IMAGE** (make sure the desired image [has been uploaded to Atlascine](#21-upload-your-media-to-create-a-media-document))
* Search for and select the related image in the popup search box
* Add an optional image caption in text box below
* Click **SAVE**

**Adding notes**

When tagging a cinemap, you can add notes to specific text segments. These notes are intended for the map editor only: they will not be shown to map viewers.

### Theme styling and grouping

*Themes* associate specific theme tags to a color and theme name, therefore highlighting any text segments or map geometries associated with those theme tags.
* Right click on a text segment and click **Themes**
* In the left-hand pane that appears, click **NEW THEME**
* pick a theme name and color, and choose which theme tags to associate to it by typing in a tag name and hitting **Enter** after each one, then click **SAVE**.

Any text segments or map geometries that are annotated with a theme tag associated with a particular theme will be styled by that theme's colour.

❗ Note that in cases where a text segment/map geometry is associated with more than one annotated tag, it will only inherit the colour associated with the last theme tag.

## 4. Creating _places_

**Note that if your mapped tags are not appearing as map geometries in your cinemap**, this is because no such place exists in Atlascine's geodatabase. You will need to add these places to your atlas. Places added to your atlas will appear in your cinemaps wherever there is a matching place tag annotation.

If you have admin rights to your atlas, you may want to see instructions for [importing multiple places at once](https://github.com/geomedialab/atlascine/wiki/Using-the-administrator-tools-page#batch-importing-place-documents) instead of creating them one by one.

### Creating a single place document

the _Data/Editor_ module (found at `ATLAS-URL/index.html?module=module.editor`) shows the places that exist in your atlas. To create a place document:

* In the _Data/Editor_ module, click **Add Place**
* Three (3) buttons appear to the left:
1. **Option 1: add a place using the map**: By clicking the pencil icon, you can create a place by adding a point to the map.
  * click on the pencil icon
  * click in the desired location on the map
  * Select the _Place_ schema from the popup
  * Enter the place name and optional [zoomScale](https://github.com/geomedialab/atlascine/wiki/Creating-Content-in-Atlascine#what-is-zoomscale)
  * Hit **SAVE**
2. **Option 2: add a place using the Geonames gazetteer**: By clicking on the _Na_ icon, you can add a place by searching for proper noun place names
  * click on the _Na_ icon
  * In the popup that appears, search for a place and select it
  * Select the _Place_ schema in the popup
  * input an optional zoomScale value and hit **SAVE**

[![Creating a place document](https://img.youtube.com/vi/8YFxWYlTdIU/0.jpg)](https://www.youtube.com/watch?v=8YFxWYlTdIU&list=PL1HEjNJ3DGFeu8XZFK-kCsHyj5lLUCDT-&index=4)

> **What is *zoomScale*?**
> `zoomScale` is a place attribute which can control cinemap behaviour in two ways:
> 1. When *[Auto-Recenter Map](https://github.com/geomedialab/atlascine/wiki/How-to-use-Atlascine#map-settings-)* is enabled, set the map scale to which a place geometry will be zoomed. For example, if you set the *zoomScale* value of a place document such as *New York City* to *10*, then cinemaps tagged with *New York City* will pan and zoom to that location at a scale that allows the user to view the entire metropolitan area (see [this table](https://wiki.openstreetmap.org/wiki/Zoom_levels) for reference on commonly-used zoom scales). By contrast, if you set the *zoomScale* of a place to 20, it will zoom in close enough to that location to see individual buildings.
> 2. When [*Zoom Threshold*](https://github.com/geomedialab/atlascine/wiki/How-to-use-Atlascine#map-settings-) is enabled, set the map scale beyond which the associated place geometry will disappear. This is especially useful in cases where you would like the centroid of large places (such as New York City or Canada) to disappear when users zoom in to a more local scale.
An atlas maintainer can [disable or enable the above zoomScale behaviour](https://github.com/geomedialab/atlascine/wiki/Managing-an-atlas-in-Atlascine#configure-map-settings) for an entire atlas. A user can also disable it in any individual map viewing instance using the [map settings widget](https://github.com/geomedialab/atlascine/wiki/How-to-use-Atlascine#map-settings-). <

## Tips and tricks

### Copying features between cinemaps

You can easily copy-paste tags, colour styling, and annotations between cinemaps. This is useful in cases where you want to duplicate a cinemap or carry over a particular tagging scheme.

* Identify the cinemap you want to copy features to by searching for it in the _Data/Editor_ module (`ATLAS-URL/index.html?module=module.editor`). You may want to keep this page open in a separate browser tab.
  * ❗ If your intention is to make an exact copy of a cinemap, create a [new, empty cinemap document](#createcinemapdoc) while making sure to link this cinemap to the same media document as the cinemap you want to duplicate.
* Now, in the _Data_ module, search for and **EDIT** *the cinemap whose features you want to copy* and click on the **TREE VIEW** tab.
* Click on the **+** icon preceding the `atlascine_cinemap` tag to show the nested categories, which should contain `settings`, `tagColors`, etc. Each of these parameters can be expanded to reveal their nested elements, each of which can be copied over to another cinemap document.
  * To copy any of these values, click on the text following the given key
  * ![output](https://user-images.githubusercontent.com/4475249/172719617-537820c5-3cdb-43bc-9142-ba39252f94b4.gif)
  * Then select all the content from inside the text box and **copy** it.
  * **Paste** this text inside the corresponding text box in the cinemap you wish to copy to.
  * Once you have pasted all the desired values into your cinemap, make sure to hit **SAVE**.

If you wish to copy over only your tagging scheme (map themes & colours), then you only need to copy over values from the `tagGroups` and `tagColors` keys. If you wish to copy everything to create an exact copy of the cinemap, **be sure to copy all fields found inside `atlascine_cinemap`. This can be done by minimizing `atlascine_cinemap` and copying its text value, which contains all necessary fields.**