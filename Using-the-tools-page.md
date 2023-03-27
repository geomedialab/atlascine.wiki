The tools page is found at `www.ATLAS-URL/tools` and can only be accessed by user accounts with [administrator rights](https://github.com/GCRC/nunaliit/wiki/Nunaliit-Documentation-for-Atlas-Builders#user-roles).

## Managing user roles

Atlascine users can have varying degrees of control over content. These are referred to as **roles**, which can be delegated by the [atlas administrator](https://github.com/geomedialab/atlascine/wiki/How-to-deploy-Atlascine#3-configuring-the-atlas):

- `nunaliit_agreement_<atlas name>`
  - Individuals who create their own user accounts on your atlas will only have this role: they do not have the ability to create, upload, modify or delete content. Content they attempt to create on Atlascine will notify administrators by email.
- `<atlas name>_layer_<username>`
  - Users with this role can create cinemap and place documents, but file uploads will require approval by vetters/administrators. Users with this role can only annotate, modify and delete cinemap and place documents that they created.
- `<atlas name>_vetter`
  - Vetters can create, upload, modify or delete content made by any user. They can also [approve or reject](https://github.com/GCRC/nunaliit/wiki/Nunaliit-Documentation-for-Atlas-Builders#approval-page) file uploads.
- `<atlas name>_administrator`
  - Administrators can do everything a vetter can do, but can also [do batch place uploads] and [add users].
- **Database administrator**
  - There can only be one database (top-level) administrator account per Atlascine instance. The username and password for this administrator is [setup during the atlas configuration process](https://github.com/geomedialab/atlascine/wiki/How-to-deploy-Atlascine#3-configuring-the-atlas).
  - The database administrator can do everything a standard atlas administrator can, but can modify the user roles of any user.

### To change a user's rights

You must be logged in as the top default *administrator* account (created during [atlas configuration](https://github.com/geomedialab/atlascine/wiki/How-to-deploy-Atlascine#3-configuring-the-atlas)). You can grant users specific [user roles](https://github.com/GCRC/nunaliit/wiki/Nunaliit-Documentation-for-Atlas-Builders#user-roles) in by doing the following:
- Under the user dropdown menu (top-right of Atlascine), Click **Tools**.
- Click the **User Management** tab.
- Enter the user you want to edit (or leave the searchbox empty to show all) and click **QUERY USERS**
- Click on the desired user
- Click **ROLES** (or alternatively, open **TREE VIEW** and then open **roles**):

###  To add a new user with limited content modification rights

You must be logged in as the top default *administrator* account (created during [atlas configuration](https://github.com/geomedialab/atlascine/wiki/How-to-deploy-Atlascine#3-configuring-the-atlas)) or as a user with *administrator rights* (`<atlas name>_administrator`). You can create new users who will be able to create, modify and delete their own place and cinemap documents, but will not be able to upload any files (e.g. media) or modify other users' content.
- Under the user dropdown menu (top-right of Atlascine), Click **Tools**.
- Click the **User Management** tab.
- Click **ADD USER**.
- Enter their display name and password.
- The user will then be able to log in using the username and password you assigned to them.



  - To grant the user rights as an **[atlas contributor](https://github.com/geomedialab/atlascine/wiki/Creating-Content-in-Atlascine)** (allowing them to upload, create and delete content), with the ability to modify any content on the atlas, *ATLASNAME_vetter*
  - To grant the user rights as an **atlas administrator** (allowing everything a vetter can do plus access to the tools page), select *ATLASNAME_administrator*
- Click **OK** and then click **SAVE**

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