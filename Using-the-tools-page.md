The tools page is found at `www.ATLAS-URL/tools` and can only be accessed by user accounts with [administrator rights](https://github.com/GCRC/nunaliit/wiki/Nunaliit-Documentation-for-Atlas-Builders#user-roles).

## Batch importing place documents

Place documents can be imported in bulk but require some preparation.

If you would like to get started by importing [the countries of the world](https://github.com/geomedialab/atlascine/blob/main/data/countries.geojson) [[src](https://github.com/gavinr/world-countries-centroids)], begin at step 3 below by copying [this code](https://raw.githubusercontent.com/geomedialab/atlascine/main/data/countries.geojson) into the Import tool.

1. Prepare a CSV file in the following format:

| id |name   |[zoomScale](https://github.com/geomedialab/atlascine/wiki/Creating-Content-in-Atlascine#what-is-zoomscale)   |lat   |lon   |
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
:exclamation: Make sure to replace any apostrophes with single quotes ('). Place names originally written in styled text editors like Microsoft Word could leave special apostrophes which will be rejected by Atlascine upon upload.

2. To convert to GeoJSON, import the CSV into [geojson.io](http://geojson.io/) (Open > File / Drag & Drop)
3. copy the GeoJSON output (in the *</>JSON* tab) and paste it in Tools > **[Import Tool](https://github.com/GCRC/nunaliit/wiki/Nunaliit-Documentation-for-Atlas-Builders#import-profile)** of your atlas (found at `ATLAS-URL/tools/import.html`).
4. Click **Verify** and then **Proceed** to create the place documents.

The place documents should now be available in your atlas and can be viewed on a map in the Editor module (found at `ATLAS-URL/index.html?module=module.editor`).

:exclamation: Note that for any subsequent batch place upload, you will need to continue from the previous maximum id value. For example, if you uploaded 46 places (numbered id 1-46), the next upload would need to start from id 47...

## Managing user roles

Individuals who create user accounts on your atlas are initiated without the right to contribute content to or administrate the atlas. When logged in with the top default *administrator* account (created during [atlas configuration](https://github.com/geomedialab/atlascine/wiki/How-to-deploy-Atlascine#3-setting-up-an-atlas)), you can grant users these specific [user roles](https://github.com/GCRC/nunaliit/wiki/Nunaliit-Documentation-for-Atlas-Builders#user-roles) by doing the following:
- Under the user dropdown menu (top-right), **Tools** > **User Management**
- Enter the user you want to edit or leave the searchbox empty to show all users, hit **QUERY USERS**
- Click on the desired user
- Click **ROLES**
  - To grant the user rights as an **[atlas contributor](https://github.com/geomedialab/atlascine/wiki/Creating-Content-in-Atlascine)** (allowing them to upload, create and delete content), select *ATLASNAME_vetter*
  - To grant the user rights as an **atlas administrator** (allowing everything a vetter can do plus access to the tools page), select *ATLASNAME_administrator*
- Click **OK** and then click **SAVE**