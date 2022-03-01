1. Backup your data directory, /configs and system.json/users.json
2. Edit system.json and remove the "AuthStrategy" value
3. Delete your users.json file.   Since we will now be using OAuth, these users will no longer exist.  And we need to delete this so the first user you sign in with after step 4 becomes an admin. 
4. This will now relaunch the initial configuration page when you navigate to Fenrus
5. Configure your OAuth details
6. You should now be signed in as a fresh admin user

## Migrate settings 
If you wish to migrate your settings from your previous user.
1. Open the backed up users.json file and find your "Uid" for your user
2. Open the new users.json and find your "Uid" for your new admin user
3. Copy the uid file from 1. /configs replacing the uid file 2.
4. Restart Fenrus.  This is needed to clear all the cache data.