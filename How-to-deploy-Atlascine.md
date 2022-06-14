This is a guide for installing and hosting your own Atlascine service for the first time.

The below instructions are best followed if you know how to navigate and edit files in the terminal. However, they are very detailed, and aim to guide a reader who does not know the terminal. Simply follow each step closely and sequentially and you might be successful! Note that these instructions periodically link to existing Nunaliit documentation which also provides verified step-by-step instructions. The whole install process typically takes around 25 minutes if you have the appropriate Linux distribution already set up (Ubuntu 18.04<).

If you would like to collaborate on a managed Atlascine platform, please [contact us](https://geomedialab.org/contact.html) directly.

## Downloads

In addition to the linux packages that you may need to download and install, Atlascine relies on two code packages:
 - the [Nunaliit source code](https://github.com/GCRC/nunaliit), provided by GCRC
 - the [atlas template](https://github.com/geomedialab/atlascine), provided by the Geomedia Lab

These required downloads are presented to you at the appropriate time in the instructions below.

## 1. Installing Nunaliit prerequisites

In order to install the Nunaliit source code on your system, make sure you are using the most suitable Linux distribution: Ubuntu 18.04. If you do not have this installed, see the following link for more guidance:
 - [GCRC/nunaliit_tutorial/wiki#step-1---download-linux-distribution-](https://github.com/GCRC/nunaliit_tutorial/wiki#step-1---download-linux-distribution-)

The following documentation walks you through the installation of Java, Couch DB, ImageMagick. ffmpeg and a few tweaks to the settings on your Ubuntu 18.04 system.

 - [GCRC/nunaliit/wiki/Prerequisite-install-on-Ubuntu-18.04-LTS](https://github.com/GCRC/nunaliit/wiki/Prerequisite-install-on-Ubuntu-18.04-LTS)

When you are finished with the prerequisite installation, you can go ahead and install Nunaliit, as described below.

## 2. Installing the Atlascine source code (Nunaliit)

- Inside a parent folder of your choice (to make one, `mkdir [you-atlas-parent-folder-name]`), clone Nunaliit into a folder (in this case we will name the subfolder `branch-for-atlascine`)
    - `git clone https://github.com/GCRC/nunaliit.git branch-for-atlascine`
- enter the folder (`cd branch-for-atlascine`), and switch to the Atlascine branch of Nunaliit.
    - `git checkout branch-for-atlascine`
- Then perform a clean install with Maven
    - `mvn clean install`
    - If your build resulted in an error, it might be due to one of several things:
        - The error indicated below can be solved by installing openjdk-8-jdk (`sudo apt install openjdk-8-jdk`). This solves an issue that may arise where the headless jdk doesn't have access to the apachePDFBox library.

        `testCreatePdfThumbnail(ca.carleton.gcrc.olkit.multimedia.apachePDFBox.ApachePDFBoxTest): Assistive Technology not found: org.GNOME.Accessibility.AtkWrapper`

- return to the parent folder (`cd ..`) and create a symlink that points from here to the service inside the code you just installed
    - `ln -s branch-for-atlascine/nunaliit2-couch-sdk/target/appassembler nunaliit`

This should be sufficient. If you want to explore more in-depth guidance, the official Nunaliit documentation for generic installations and configurations can be found here:
 - [GCRC/nunaliit_tutorial](https://github.com/GCRC/nunaliit_tutorial/wiki)

## 3. Setting up an atlas

- Again inside your parent folder, which now contains a folder called `branch-for-atlascine` as well as a symlink called `nunaliit`, clone the atlas template from Gitlab to a new subfolder with a name of your choice (preferably a short name without any spaces and which can also provide a working title for your atlas). This folder will contain all your atlas files
    - `git clone https://github.com/geomedialab/atlas-template.git [atlas-folder-name]`
- Enter your new atlas folder (`cd [you-atlas-folder-name]`). Depending on what you are doing, you may want to use one of the existing atlas template custom branches. For the default Atlascine setup though, simply continue here by configuring your atlas:
    - `../nunaliit/bin/nunaliit config`
        - Here, you will need to provide the following:
            - **atlas name** (it is best if you use the same name as the one you just used to name your atlas folder);
            - the Couch DB **port number** (the default is fine);
            - a name for your **content database;**
            - whether or not you wish to **manually review online submissions** (uploads, content modifications) to your atlas;
            - a name for your **submissions database** (if you enabled the previous option);
            - and an **admin username** (the default is fine);
            - the **admin user password;**
            - the **port number** where your atlas will reside;
            - an optional Google Maps API key (if you plan on using WMTS basemaps by Google, for example)
- Then update your atlas. This will send the files contained inside your atlas folder to the database. Since this will be your first atlas update and you will be populating the Couch DB database for the first time, the command could take several minutes.
    - `../nunaliit/bin/nunaliit update`
- After doing this, you should be able to run your atlas using the run command (from inside your atlas folder, as with all nunaliit commands, you would need to point to you nunaliit symlink like so`../nunaliit/bin/nunaliit run`). The atlas should then be visible at `localhost:[your-port-number]` (the port number you indicated during configuration) in your web browser.

## 4. Making your atlas run as a service

- To avoid needing to restart your atlas manually every time your machine shuts down for whatever reason, it's best to set up your atlas as a service. See the following step-by-step instructions for doing this (these instructions will ask you to copy a `nunaliit-[atlasname].service` file located in the `extra` folder of your atlas folder to `/etc/systemd/system/`):
  - [GCRC/nunaliit/wiki/Nunaliit-Documentation-for-Atlas-Builders#configuring-service-with-systemd](https://github.com/GCRC/nunaliit/wiki/Nunaliit-Documentation-for-Atlas-Builders#configuring-service-with-systemd)

Note that to edit a file in the terminal, you can use the command `vi filename`to open it in the Vim text editor. To add text to a filename once opened in Vim, navigate to where you want to add something and press ***i*** to then type in whatever needs adding. When you're done, press the **escape key** and then type ***:wq*** to save and exit the document.

## 5. Configuring your atlas for the web

- To make your atlas **visible on the web**, make sure you have an available domain name (*example.com*) and follow the step-by-step instructions listed here: [https://github.com/GCRC/nunaliit/wiki/Proxying-Nunaliit-with-Apache2-and-SSL](https://github.com/GCRC/nunaliit/wiki/Proxying-Nunaliit-with-Apache2-and-SSL) (note that these instructions apply to Ubuntu 18.04 as well)

    Note:

    - The port number that you indicate here should be the same as the one you used in the [configuration steps]() indicating where your atlas resides
    - In the step where you are [asked to create an apache config file](https://github.com/GCRC/nunaliit/wiki/Proxying-Nunaliit-with-Apache2-and-SSL#create-an-apache-config-file), you may elect to instead paste the text indicated into a file called `001-rs-atlascine.concordia.ca-ssl.conf` instead of `001-rs-atlascine.concordia.ca.conf`,
    - If you have additional subdomains related to specific additional atlases, for example, then add `RewriteEngine On` above `ProxyRequests Off` in your apache config file. Rewrite rules for assigning a subdomain to a specific atlas and its port number can then be added below the `</Proxy>` tag in your apache config file like so:

        ```jsx
        RewriteRule ^/slug$ /atlasfoldername/ [R]
        ProxyPass /atlasfoldername/ http://127.0.0.1:808X/
        ProxyPassReverse /atlasfoldername/ http://127.0.0.1:808X/
        ```

        You will also need to paste the following below the above and before the line starting with `SSLCertificateFile`

        ```jsx
        ProxyPass / http://127.0.0.1:8080/
        ProxyPassReverse / http://127.0.0.1:8080/
        ```
## 6. Setting up the mail server

You will also need to set up what email server will be used to send out email notifications to users regarding their content upload approvals and so on. This is especially important to do if you plan on managing an atlas with multiple users and content uploads and modifications.

To edit the mail server properties, inside your atlas folder, navigate to the `config/` folder and then open the `mail.properties` folder.

- `cd config` and then `vi mail.properties`
- Your *mail.properties* file should be structured like below. Be sure to add your info in places marked in square brackets.

```jsx
mail.transport.protocol=[insert here, ex. smtp]
mail.smtp.host=[url]
mail.smtp.port=[port number]

upload.sender=youremail@youremail.com|[email display name]
upload.approval.url=https://example.com/tools/upload.html
upload.submission.url=https://example.com/tools/upload.html
upload.sendNotification=true

user.sender=youremail@youremail.com|[email display name]
user.url.creation=https://example.com/tools/user_creation.html
user.url.passwordRecovery=https://example.com/tools/user_password_recovery.html
user.sendNotification=true
```

- After updating *mail.properties*, make sure to update your atlas (`../nunaliit/bin/nunaliit update`) and restart your atlas service (`systemctl restart nunaliit-ATLASNAME.service`) for the changes to take effect.

# Optional additional settings

## Make atlas password protected

In cases where you want your online atlas to be viewed only by a controlled set of users, you might want to create a password, which will prompt any users visiting your atlas' web url.

- As indicated at the bottom of [t](https://github.com/GCRC/nunaliit/wiki/Proxying-Nunaliit-with-Apache2-and-SSL)his page [https://github.com/GCRC/nunaliit/wiki/Proxying-Nunaliit-with-Apache2-and-SSL#optional-note](https://github.com/GCRC/nunaliit/wiki/Proxying-Nunaliit-with-Apache2-and-SSL#optional-note) , paste the following into the apache config file you created when [configuring your atlas for the web](). You can paste it between the line containing `ProxyRequests Off` and `<* Proxy>`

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

## Set default map location

You can set the default location for the stories module of an atlas by modifying the values of *initialBounds* inside the *canvas.json* file (`.../docs/module.stories/nunaliit_module/canvas.json`). This location is expressed as a bounding box with the first 2 values being the longitude and latitude of the bottom-left corner, and the 3rd and 4th values reflecting the longitude and latitude of the top-right corner:
```json
"initialBounds": [
   -73.66,
    45.52,
   -73.59,
    45.53
]
```
## Set default basemap

Basemaps are selectable by the user from the map's *Layer Selector* widget. In *canvas.json* (`.../docs/module.stories/nunaliit_module/canvas.json`), You can set the default basemap by moving the desired element to the beginning of the *backgrounds* array. In the following example, *Stamen Tonerlite* is the default basemap:

```json
"backgrounds": [
	{
			"name": "Stamen TonerLite",
			"type": "stamen",
			"options": {
					"layerName": "toner-lite"
			}
	},
	{
			"name": "Stamen Terrain",
			"type": "stamen",
			"options": {
					"layerName": "terrain"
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
## Configure map settings

You can specify which map interactions are enabled and which map geometries are loaded by default for the stories module of your atlas. These settings are configurable inside the *canvas.json* file (`.../docs/module.stories/nunaliit_module/canvas.json`).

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
  
- `initialCinemapToMapSettings`: Below are some settings for defining how the map responds to the progression of your cinemap's timeline and/or user interactivity. Each can be set to true or false to define how cinemaps are initiated by default in your atlas. These settings are also configurable by the user in the settings widget on the map after it is loaded, but will only affect their instance temporarily.
  - `fitMap`
    - When set to true, pan/zoom map view to location of place tag currently in focus
  - `animateMapFit`
    - When set to true, animate fitMap feature (instead of an instant pan/zoom, the fitMap feature will show a more gradual movement of the map).
    - When set to true and fitMap is set to false, fitMap will be overridden to true.
  - `displayMedia`
    - When set to true, slide open lefthand pane to show any image media attached to annotated text currently in focus
  - `zoomThreshold`
    - When set to true, the *zoomScale* attribute of any place currently in focus will be applied. This means that when zoomed in beyond a given zoomScale, the map geometry will disappear.