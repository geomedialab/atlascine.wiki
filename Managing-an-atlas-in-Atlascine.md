This is a guide for managing your own self-hosted Atlascine Atlas (see [instructions on how to deploy](https://github.com/geomedialab/atlas-template/wiki/How-to-deploy-Atlascine) first). This page was written by [roikle](https://github.com/roikle) and is adapted by the [Geomedia Lab](https://github.com/geomedialab)

This documentation builds on the existing [Nunaliit Documentation for Atlas Builders](https://github.com/GCRC/nunaliit/wiki/Nunaliit-Documentation-for-Atlas-Builders), which should also be referred to for more comprehensive support on being an atlas administrator.

Actions described below require you to have admin rights to the atlas you are editing. The **Tools page** is accessible to users with admin rights and is located in the dropdown that appears when clicking your logged-in profile name at the top-right of Atlascine.

---

Since the atlas you have cloned is a template, dummy content is in place which will need to be updated with your original content.

## Updating Wiki Documents:
The template contains no wiki documents, but does include dummy text for where you would link a wiki doc to a module.

In this template's modules you may find in either/both of the en.html and the utilities.json files, the text `insert_wiki_doc_id`. You will need to replace this text with the doc id of the wikidocument you wish to show up. To do this following the following steps;

1. Login to the atlas.
2. Create a new wikidocument in the atlas (note: this is easiest to do from the **Data Browser** tool on the tool page).
3. Add some sample text content (you can revisit and edit this later)
4. Open the Tree view of the newly created wikidocument, and copy it's document id.
5. On disk, replace the `insert_wiki_doc_id` values in the module's *en.html* and *utilities.json* files with the copied document id.
    * Note that these files can be found in the module folder for your wiki module (e.g. for the About module, which is shipped by default with Atlascine, the files can be found under `docs/module.about/nunaliit_module`).
6. Run an `nunaliit update`.

## Updating the home page slides:
The atlas template includes a home page with a working slide show, but with 3 dummy slides images with loren ipsum dummy text content.

To update this you will need to do the following;

1. If you're adding new images to the page, add them to the htdocs directory. I recommend the htdocs/images directory (note: you should see 3 slides image files already in there).
2. In the docs/module.home/introduction/content directory you will find the module's en.html file. Open this file for editting.
3. In this file you will be able to replace the background-image url references to the dummy images (e.g. replace `<div class="jr_slideshow_slide" style="background-image:url('./images/slide1.jpg')">` with `<div class="jr_slideshow_slide" style="background-image:url('./images/my_new_slide.jpg')">`)
4. Additionally you will be able to replace the text content found beneath the image you replaced in step 3.

*Tip:* For full width slide images, I commonly try to have images which are a minimum of 2000px * 800px in dimensions. Since this is a large image, which can effect load times, it may be worth applying an image compression to the image (note: be careful to note over-compress the images since this will produce pixelated results).

## Updating web page styling:
Atlas style changes can be performed by adding style rules in the `htdocs/css/atlas.css` file.

*Note*: If the style rules are not being picked up, use the browser developer tools to inspect the element. It's possible a more specific css rule is over-riding your new rule.

## Adding Videos and SRT Files:
The template atlas comes with no Cinemap, media, or subtitle files.

Steps for creating these are outlined in the "How to use Atlascine" Wiki page. When media is uploaded, it get's stored on disk in the media/ folder.

Note: If you need a sample video and SRT document, you can find one at http://www.storiesinflight.com/js_videosub/

## Importing place documents

Place documents can be imported in bulk but require some preparation.

1. Prepare a csv in the following format:

| id |name   |zoomScale   |lat   |lon   |
|----|---|---|---|---|
| 1  |Montreal   |7   | 45.49  |-73.59   |
| 2  |New York City   |11   |40.75   |-73.98   |
|...    |...   |...   | ...  | ...  |

(In a text editor, the table would look like below)
```
id,name,zoomScale,lat,lon
1,Montreal,7,45.49,-73.59
2,New York City,12,40.75,-73.98
...
```
2. Import it into [geojson.io](http://geojson.io/) (Open > File / Drag & Drop) to convert to GeoJSON
3. copy the GeoJSON output (in the *</>JSON* tab) and paste it in Tools > **Import Tool** of your atlas.
4. Click **Verify** and then **Proceed** to create the place documents.

The place documents should now be available in your atlas.