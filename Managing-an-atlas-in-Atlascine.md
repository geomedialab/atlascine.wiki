This is a guide for managing your own self-hosted Atlascine Atlas (see [instructions on how to deploy](https://github.com/geomedialab/atlas-template/wiki/How-to-deploy-Atlascine) first). This documentation builds on the existing [Nunaliit Documentation for Atlas Builders](https://github.com/GCRC/nunaliit/wiki/Nunaliit-Documentation-for-Atlas-Builders), which should also be referred to for more comprehensive support on being an atlas administrator.

The actions described below require you to:
1. have access to the server on which atlascine is hosted and
2. have a user account with administrator rights to the atlas you are editing.

In many instances, atlas administrators will need to access the **Tools page** which is located in the dropdown that appears when clicking your logged-in profile name at the top-right of Atlascine.


## Make atlas password protected

In cases where you want your online atlas to be viewed only by a controlled set of users, you might want to create a password, which will prompt any users visiting your atlas' web url.

- As indicated at the bottom of [this page](https://github.com/GCRC/nunaliit/wiki/Proxying-Nunaliit-with-Apache2-and-SSL#optional-note), paste the following into the apache config file you created when [configuring your atlas for the web](https://github.com/geomedialab/atlascine/wiki/How-to-deploy-Atlascine#5-configuring-your-atlas-for-the-web). You can paste it between the line containing `ProxyRequests Off` and `<* Proxy>`

    ```jsx
    <Location />
    	AuthName "atlasname"
    	AuthType Basic
    	AuthUserFile /home/nunaliit/[you-atlas-parent-folder-name]/htpasswd
    	Require valid-user
    </Location>
    RequestHeader unset Authorization
    ```

- You will also need to create the password from inside your parent atlas folder
    - enter`htpasswd -c htpasswd atlas-name` from inside the parent atlas folder (which already contains your atlas folder, branch-for-atlascine folder and symlink) and you will be prompted to enter a password.
    - you will then need to restart apache 2 for the password to be activated
        - `systemctl restart apache2`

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

## Choosing a default style theme (legacy, dark or light):

To set a default skin for an Atlascine instance, replace the default `css.theme.legacy` in [`htdocs/js/index.js`](https://github.com/geomedialab/atlascine/blob/main/htdocs/js/index.js) following [line 150](https://github.com/geomedialab/atlascine/blob/main/htdocs/js/index.js#L150) such that `if (themeCookie === null) themeCookie = "css.theme.dark";` for dark mode or `if (themeCookie === null) themeCookie = "css.theme.light";` for light mode.


## Customizing web page styling:
Atlas style changes can be made inside the `htdocs/css/atlas.css` file for the *Classic* theme, and inside `htdocs/css/atlascine.css`, `htdocs/css/atlas.css` and `htdocs/css/atlas.css` for the *Light* and *Dark* themes.

*Note*: If the style rules are not being picked up, use the browser developer tools to inspect the element. It's possible a more specific css rule is over-riding your new rule.

# Customizing map appearance and behaviour

Maps inside the **Stories** and **Themes** modules can be customized by modifying the *canvas.json* file (found at `.../docs/module.stories/nunaliit_module/canvas.json` and `.../docs/module.multiStories/nunaliit_module/canvas.json` respectively).

## Set default map location

In *canvas.json*, you can set the default location of an atlas by modifying the values of *initialBounds*. This location is expressed as a bounding box with the first 2 values being the longitude and latitude of the bottom-left corner, and the 3rd and 4th values reflecting the longitude and latitude of the top-right corner:
```json
"initialBounds": [
   -73.66,
    45.52,
   -73.59,
    45.53
]
```
## Managing basemaps

### Set a default basemap

Basemaps are selectable by the user from the map's *Layer Selector* widget. In *canvas.json*, You can set the default basemap by moving the desired element to the beginning of the *backgrounds* array. In the following example, *Stamen Tonerlite* is the default basemap:

```json
"backgrounds": [
	{
			"name": "Stamen Toner",
			"type": "stadia",
			"options": {
					"layerName": "stamen_toner"
			}
	},
	{
			"name": "Stamen Terrain",
			"type": "stadia",
			"options": {
					"layerName": "stamen_terrain"
			}
	},
	{
			"name": "OSM",
			"type": "osm",
			"options": {
					"url": "https://{a-c}.tile.openstreetmap.org/{z}/{x}/{y}.png"
			}
	}
]
```
### Enabling Stadia maps usage

The default Atlascine template provides several layers from Stadia Maps. To use them, you will need to [create an account on their website](https://client.stadiamaps.com/signup/?) and enable it [by providing your project's domain name](https://docs.stadiamaps.com/authentication/#domain-based-authentication).

### Add a satellite imagery basemap (Bing)

You can add the option to use a satellite basemap in your atlas. Bing maps is recommended since its [terms of use](https://www.microsoft.com/en-us/maps/product) are more permissive than other providers. To add a Bing satellite layer to your maps, paste the following in the *backgrounds* array inside *canvas.json* if it is not already there:

```json
{
        "name": "Bing Satellite Maps",
        "options": {
            "key": "your key goes here",
            "imagerySet": "Aerial"
        },
        "type": "bing"
}
```

You will need your own API key to put in the *key* field, which you can obtain by following [these simple instructions](https://docs.microsoft.com/en-us/bingmaps/getting-started/bing-maps-dev-center-help/getting-a-bing-maps-key#creating-a-bing-maps-key).

## Configure map behaviour settings

You can specify which map interactions are enabled and which map geometries are loaded by default in your atlas. These settings are configurable inside *canvas.json*.

```json
"initialFeatureDisplay": "all",
"initialCinemapToMapSettings": {
	"fitMap": true,
	"animateFitMap": true,
	"displayMedia": true,
	"zoomThreshold": true
```
See a detailed explanation for each parameter below:
- `initialFeatureDisplay`: You have the choice of the following values to define what overlays are enabled by default. Overlays are always selectable in the layer selector of the map.
  - `none` - Do not show any features initially (no rings or lines)
  - `donut` - Show only donuts (rings) initially (no lines)
  - `all` - Show all features (default).
  
- `initialCinemapToMapSettings`: Below are some settings for defining how the map responds to the progression of your cinemap's timeline and/or user interactivity. Each can be set to true or false to define how cinemaps are initiated by default in your atlas when loaded. These settings are also configurable by the user in the settings widget on the map after it is loaded, but will only affect their instance temporarily. The following settings correspond to the [map configurations described here](https://github.com/geomedialab/atlascine/wiki/How-to-use-Atlascine#map-settings-).
  - `fitMap`: When set to true, enables *auto-recenter map* behaviour on map load.
  - `animateMapFit`: When set to true, *animate* auto-recenter map behaviour. When set to true and *fitMap* is set to false, *fitMap* will be overridden to true.
  - `displayMedia`: When set to true, enable the *display images* feature.
  - `zoomThreshold`: When set to true, apply *zoom threshold* behaviour.