#Introduction

The following guide can assist you with migrating a Drupal 6 or Drupal 7 source site into a Drupal 7 destination site using the UG Migrate D6 and UG Migrate D7 modules (respectively). If information is missing in this wiki, see https://trello.com/c/dpxetsdb/113-running-a-migration for more guidance (eventually all information on those cards should be in this guide).

##Terms

- **Destination Site** - this refers to the destination site for your migration. You are migrating TO this site.
- **Legacy Site** - this refers to the source site for the migration. You are migrating FROM this site. Used interchangeably with Source site.
- **Source Site** - this refers to the source site for the migration. You are migrating FROM this site. Used interchangeably with Legacy site.
- **sites/... folder** - Typically we are referring to the sites folder in the Drupal installation directory
- **profiles/... folder** - Typically we are referring to the profiles folder in the Drupal installation directory 

#Table of Contents

1. [Configure your Destination Site](#configure-your-destination-site)
1. [Analyze Source Legacy Site Mappings](#analyze-source-legacy-site-mappings)
1. [Filling out the Migration Settings File](#filling-out-the-migration-settings-file)
1. [Running a Migration](#running-a-migration)
      - [Troubleshooting](#troubleshooting)
1. [Post-Migration Steps](#post-migration-steps)

---
#Configure your Destination Site
The following steps assume that you have already created an empty Drupal destination site using the AODA Drupal framework. You will be migrating into this site from your source Drupal 6 or Drupal 7 site.

## Configure Files Directory (Public & Private)

1. **Ensure public/private folders exist**: Ensure public and private folders are available in the sites/uoguelph.ca.SITE/files directory. If they are not there, create them.
2. **Update file permissions:** Ensure files (recursively) is owned by wsadmin, grouped under apache, and ensure apache has read and write access (recursively)
3. **Configure public and private folders:** Under Configuration, select File System (under Media) and ensure public and private folders are configured as follows - public: "sites/uoguelph.ca.[sitename]/files/public" and private as "sites/uoguelph.ca.[sitename]/files/private" -- press Save configuration

## Configure URL Alias patterns

- **Default path pattern:** ```[node:menu-link:parents:join-path]/[node:title]```
- **Banner:** ```content/banner/[node:title]```
- **Course outline:** ```course-outlines/[node:title]```
- **Event:** ```events/[node:field-event-date:value:custom:Y]/[node:field-event-date:value:custom:m]/[node:title]```
- **FAQ:** ```faq/[node:title]```
- **Feature:** ```content/feature/[node:title]```
- **News:** ```news/[node:created:custom:Y]/[node:created:custom:m]/[node:title]```
- **Profile:** ```people/[node:title]```
- **Service:** ```services/[node:title]```

**Troubleshooting note:** If the tokens are not working correctly, try turning Entity Tokens to allow for both hyphen and underscore tokens.

## Turn off Client Account Activation Emails
This allows us to bulk migrate user accounts without notifying users every time we block or activate their accounts during migration. Once the migration is complete and you have handed the site back to the client, remember to turn this back on.
1. Under Configuration, select Account Settings. Under Emails / Account activation
2. Ensure "Notify user when account is activated" is unchecked.

## Enable Modules
1. Enable all feature content types that you are planning to migrate into (eg. Page, News, etc.).
2. If migrating from a Drupal 6 site, enable the UG Migrate D6 module (ensure UG Migrate D7 is disabled).
3. If migrating from a Drupal 7 site, enable the UG Migrate D7 module (ensure UG Migrate D6 is disabled).
3. Ensure the following base features are turned on:
   - ug_path_breadcrumbs

## Bind the LDAP service account
1. Go to Configuration / People / LDAP Configuration / 2. Servers
2. Select Edit on the UG Central Directory
3. Scroll down to Binding Method and select Service Account Bind
4. Paste "uid=drupalpx,ou=people,o=uoguelph.ca" into DN for non-anonymous search
5. In KeePass search for the "Drupal LDAP User", copy the password and paste into "Password for non-anonymous search"
6. Scroll down and click "Update"

## Set up Database Legacy Credentials

1. Open the settings.php file in your destination site folder
2. Find the $databases array containing your site's database credentials (eg. name, username, password, host, etc.). It should look like the following:
   ```php
$databases = array (
  'default' =>
  array (
    'default' =>
    array (
      'database' => 'database_name',
      'username' => 'database_username',
      'password' => 'database_password',
      'host' => 'localhost',
      'port' => '',
      'driver' => 'mysql',
      'prefix' => '',
    ),
  ),
);

   ```

3. Inside the $databases array, copy the default array (the entire thing up to the last comma, not including the last parenthesis and semi-colon).

4. Paste your copied array directly below the default array (but still inside the $databases array).

5. If you are migrating from a Drupal 7 site, change the name of your copied array from 'default' to 'legacy_d7'. If you are migrating from a Drupal 6 site, change the name of your copied array to 'legacy_d6'. 

6. Inside your copied array (legacy_d7 or legacy_d6), update the database name, username, and password to match the details of the site your are migrating from.

When you are finished, the $databases array should look as follows:

```php
$databases = array (
  'default' =>
  array (
    'default' =>
    array (
      'database' => 'database_name',
      'username' => 'database_username',
      'password' => 'database_password',
      'host' => 'localhost',
      'port' => '',
      'driver' => 'mysql',
      'prefix' => '',
    ),
  ),

  //call this legacy_d6 if you are migrating from a Drupal 6 site
  'legacy_d7' =>
  array (
    'default' =>
    array (
      'database' => 'source_database_name',
      'username' => 'database_username',
      'password' => 'database_password',
      'host' => 'localhost',
      'port' => '',
      'driver' => 'mysql',
      'prefix' => '',
    ),
  ),
);

```

## Set up Legacy Database and Files
At this point, you should already have created an empty destination site. You should also have a database user associated with each site. You are now going to make a copy of the source site database on the AODA dev server.

### Prepare the legacy database holder on the AODA dev server
1. On the AODA dev server, navigate to the sites folder for the empty destination site you created (the one you are going to migrate into)
2. Open the settings.php file and take note of the ```username``` listed in the default section of the $databases array
3. Close the settings.php file and type ```mysql```
4. Create a holder site for your source legacy database (replacing ```SITENAME``` with the name of the site you are migrating): ```create database SITENAME_legacy;```
6. Give your site database user access to the legacy database you just created: ```grant all on SITENAME_legacy.* to 'USERNAME'@'localhost';```
7. Type ```show grants for 'USERNAME`@'localhost';``` to confirm that the user has access to the database.

### Prepare the legacy files holder on the AODA dev server
1. On the AODA server, navigate to /var/tmp
2. Create a directory to hold your legacy source files: ```mkdir SITENAME_holder```
3. In a browser, navigate to your source site and search for a public image or file on the site. Right click on the image or file and select "Open in a new tab". Take a look at the browser URL. You should see something like ```/sites/uoguelph.ca.SITENAME/files``` in the URL. If you do not see a /sites folder in the URL (eg. if you see /system instead), search for another image or file and repeat the process until you find a good sample. Then copy everything in the browser url from ```sites``` down to ```files``` and paste it in a notepad so you remember it. 
4. Return to the AODA server /var/tmp/SITENAME_holder directory
5. Inside the SITENAME_holder directory, mimic the folder structure you saw on the site. For example, if you saw /sites/uoguelph.ca.SITENAME/files, you would type: ```mkdir -p sites/uoguelph.ca.SITENAME/files```

### Copy the legacy database to the AODA dev server
The following steps involve the live production site. Be extra careful and make sure you understand how [mysqldump](http://tltech.com/info/mysql-via-ssh/) works before proceeding. If you are unsure about any of the following steps, ask for assistance.

1. Go to the server containing your source site
2. Find the name of the source site database you wish to copy: ```mysql``` followed by ```show databases;```
3. Take note of the name of the source site database you wish to copy, type ```exit```
4. Use the following command (replacing ```SOURCE_SITE_DB``` with the database name you wish to copy, ```AODA_DEVSERVER ``` with the name of the AODA dev server AND ```SITENAME_legacy``` with the name of the holder database you just created on the AODA dev server) ```mysqldump SOURCE_SITE_DB | ssh AODA_DEVSERVER 'mysql SITENAME_legacy'```

### Copy the legacy site files to the AODA dev server
The following steps involve the live production site. Be extra careful and make sure you understand how [rsync](https://linux.die.net/man/1/rsync) works before proceeding. If you are unsure about any of the following steps, ask for assistance.

1. Navigate to the folder containing your source site files. It will likely be in a directory called ```/drupal/sites/uoguelph.ca.SITENAME``` or something to that effect. Ask for assistance if you cannot find it.
2. You should now be a folder containing the files directory for your source site. Type ```ls`` to confirm that the files directory is there. Remember that the following command depends upon you being in the right location.
3. Copy the legacy site files from here TO the AODA dev server. Remember to replace AODA_DEVSERVER with the name of the AODA dev server and SITENAME with your sitename (Note: if your path in /var/tmp/SITENAME_holder differs from /sites/uoguelph.ca.SITENAME, change the directory accordingly.): ```rsync -rva files AODA_DEVSERVER:/var/tmp/SITENAME_holder/sites/uoguelph.ca.SITENAME```

---
# Analyze Source (Legacy) Site Mappings
This steps assumes you have access to the [AODA Drupal Migration Overview spreadsheet](https://docs.google.com/spreadsheets/d/1Lbg_nbKCfVjpxJDeo6bKOcTbi2lgUV221VVP86GCU3k/edit#gid=0). If you do not have access, you can create your own spreadsheet with the necessary mappings for each field, provided you have a list of all the fields for each AODA Drupal framework feature content type.

##Step 1 - Set up Site Mappings spreadsheet

1. Duplicate the [Template] tab on the [AODA Drupal Migration Overview spreadsheet](https://docs.google.com/spreadsheets/d/1Lbg_nbKCfVjpxJDeo6bKOcTbi2lgUV221VVP86GCU3k/edit#gid=0) 
2. Rename the duplicated tab as the sitename.
3. Duplicate an existing site column on the Migration overview tab and rename to match the name of the new [Template] tab

##Step 2 - Analyze Legacy Database

###Tips
- Paste SQL results into Sublime 2 text editor. Shift-right click at the start of a column and drag down to make a vertical selection. Helps with cleaning up rows and columns.
- If you need more rows of a certain category (eg. menus), insert rows below the type of row you need. Copy the type of row you need and paste into the inserted rows. This will bring along any conditional formatting or functions.

###Column Guide

- **Migrate?:** For each row, use this column to specify whether or not to migrate. Specify either Yes, No, TBD, or Manual (if it needs to be done manually)
- **Status:** Use this column to specify status of migration. If you do not plan to migrate the data, you can right away specify "Ignore" or "None" (e.g. if there is no content). After you have run a successful migration, confirm that the data has come through, then specify "Done" for each row where data has come through. If data does NOT come through, specify "Issues" and add a comment under the Comment column.

###Step 3 - Querying the Database
Note: Commands are specific to D7 source websites. For Drupal 6 sql queries, see next section.

For each row category (eg. menu, menu links, roles, etc.), do the following:

1. **menu:** Run ```SELECT menu_name FROM menu_custom;``` . Add the results under Source Field. Use the command ```Select link_title from menu_links where menu_name="<item from above list>"``` to help you determine if you plan to migrate a menu. If you plan to migrate a menu, add "Yes" under Migrate? column and a 1 under Total. If you are not sure, add "TBD" under Migrate? and a 0 under Total. Otherwise add a "No" under Migrate column, an "Ignore" under Status, and a 0 under Total. For any Drupal system menus that do not need to be migrated, such as navigation, management, shortcut-set-1, and user-menu, specify "No" under the Migrate? column.
2. **menu (TOTAL):** If you plan to migrate menus, add "Yes" under the Migrate? column. When the full migration is complete (with no issues), add "Done" under the Status column. Otherwise specify either "Ignore","None", or "Issues".
3. **menu links:*** Run ```SELECT l.menu_name, COUNT(l.link_title) as num_of_links FROM menu_links as l JOIN menu_custom as m where m.menu_name=l.menu_name GROUP BY menu_name;```. Add the menu names to Source Field column. Add the number of links data to Total column.
4. **menu links (TOTAL):**  If you plan to migrate menus, add "Yes" under the Migrate? column. When the full migration is complete (with no issues), add "Done" under the Status column. Otherwise specify either "Ignore","None", or "Issues".
5. **users:** If you plan to migrate users (usually yes), add "Yes" under Migrate? column. When migration is complete, add "Done" under Status column. Use ``` SELECT count(uid) FROM users;``` to input data under Total column (for total number of users). Note that after migration, the total number of users and the number of imported users will be off by 1 since we do not migrate User 1.
6. **files:** Run ```SELECT count(fid) from file_managed;``` After migration, confirm that all necessary files are in the file_managed database on the destination site.
7. **roles:** Run ```SELECT name from role;```. Add the results to [row: roles / col: Source Field]. For administrator, anonymous user, and authenticated user, add No under the Migrate? column and "Ignore" under the Status column. If you plan to migrate the other roles, add Yes under Migrate?. When migration is completed successfully, add "Done" under Status.
8. **roles (TOTAL):** If you plan to migrate roles, add "Yes" under the Migrate? column. When the full migration is complete (with no issues), add "Done" under the Status column. Otherwise specify either "Ignore","None", or "Issues".
9. **taxonomy:** Run ```SELECT v.name as vocab_name,v.machine_name, COUNT(d.name) as num_terms FROM taxonomy_term_data as d JOIN taxonomy_vocabulary as v WHERE d.vid=v.vid GROUP BY v.name;``` (see below for D6 version) Add the results from the machine_name column under Source Field column. For each result, add a 1 under the Total column.
10. **taxonomy (TOTAL):** If you plan to migrate taxonomies, add "Yes" under the Migrate? column. When the full migration is complete (with no issues), add "Done" under the Status column. Otherwise specify either "Ignore","None", or "Issues".
11. **nodetypes:** Run ```SELECT COUNT(node.nid) as node_count, node.type from node group by node.type;``` Add the results from the type column under Source Field column. Add the results from the node_count column under Total.  If you plan to migrate a nodetype, add "Yes" under Migrate? column and add the destination content type (machine name) under the Destination Field column (for example, if you plan to migrate article into the AODA platform news content type, you would put "news" here). If you are not sure, add "TBD" under Migrate?. Otherwise add a "No" under Migrate column and an "Ignore" under Status.
12. **fields:** Run ```SELECT field_name, bundle, entity_type FROM field_config_instance ORDER BY bundle;``` (see below for D6 SQL version). Add results from field_name column under Source Field column. Add results from bundle under Source Entity column. If you are planning NOT to migrate any of these fields, put a No under the Migrate column and an "Ignore" under the Status column.

###Step 4 - Mapping Node Fields
This will involve the spreadsheet.

For each content type that you are planning to migrate:

1. **Confirm which source nodetypes you plan to migrate:** Check the **nodetype** rows which have a Yes under the Migrate column. Under the Destination Field column, you will see the machine name of the content type you are migrating **to**. Source Field column will tell you the content type you are migrating **from**.

2. **Confirm there are category rows associated with each destination nodetype you plan to migrate into:** Towards the lower end of the spreadsheet, there are a number of rows associated with the content types in the AODA platform (eg. page, news, event, banner, faq). You should see rows associated with each content type you are planning to migrate to as well as destination fields associated with each destination nodetype. If you do not see a destination content type that you KNOW exists on the AODA platform, just add it beneath the existing ones. Include any destination fields that are associated with the added content type. You can remove any category rows associated with nodetypes you are not migrating.

3. **Find the source fields for each source nodetype you plan to migrate:** For each source nodetype you plan to migrate, check the **fields** rows and find all fields which match the source nodetype you plan to migrate (look under the Source Entity column to match the source content type. For example, if you plan to migrate the article content type, you would see "article" under the Source Entity column)

4. **Map the source fields for each source nodetype to the destination fields for each destination nodetype:** For each field found in the previous step (ie. fields associated with your source nodetype), try and match the field to a destination field for your destination nodetype. For example, if you have a location field associated with a source event content type (eg. field_source_event_location), you would copy this field name and paste it under the Source Field column that matches the row for [Migration: event / Destination Field: field_event_location]. Once you've associated the field name with a destination field type, you can delete the **fields** row where you copied it from. If you are unable to match all the fields for the source content type, add another row in the content type section, paste the unmapped field under Source Field and leave Destination Field blank. This way we know it exists, and you can include a TBD if you need to figure out what to do or a No if you do not plan to migrate it.


###D6-specific SQL commands

**taxonomy:** ```SELECT vid, name FROM vocabulary;```
**fields:** ```SELECT type_name, field_name FROM content_node_field_instance ORDER BY type_name;```

----
# Filling out the Migration Settings File

Before starting this step, ensure there is a migration spreadsheet under [Migration Overview - Status of Migrations](https://docs.google.com/spreadsheets/d/1Lbg_nbKCfVjpxJDeo6bKOcTbi2lgUV221VVP86GCU3k/edit#gid=1213241399) spreadsheet. Fill out all the details in the spreadsheet before you start. Ensure the Status of each migration is updated in real-time (allows multiple developers to work on the same migration).

1. Make a copy of the ```profiles/ug/modules/ug/ug_migrate_d7/migrate_settings_d7.php``` file and paste into your destination site folder (sites/uoguelph.ca.SITE). If doing a D6 migration, make a copy of  ```profiles/ug/modules/ug/ug_migrate_d6/migrate_settings_d6.php```
2. 

>WORK IN PROGRESS

##Migrating Book

You will likely need to add the following code to your migrate settings file if you plan on migrating book.

```
  $book_arguments = array(
    'source_book_node_type' => 'book',
    'source_book_term_category' => '',
    'source_book_term_keyword' => '',
    'source_book_title' => 'title',
    'source_book_body' => 'body',
  );

```

---
#Running a Migration

## Migrating from a Source Site to a Destination Site

This step assumes you have added your legacy/source site database details into your destination site settings.php file. It also assumes that you have created a migrate_settings_d7.php or migrate_settings_d6.php file and saved it in the destination site folder.

1. Run ```drush mreg``` to register your migration settings file.
2. Run ```drush cc all`` to clear the cache before you run the migration.
3. Run ```drush ms``` to check the status of your migration (and confirm that your migration registered alright). You should see a listing of all your registered migrations. All migrations with associated content should have a positive number showing under Total and a 0 under Imported. (For example, a News migration where you are planning to migrate 10 items will have a 10 under Total and a 0 under Imported because you have not run the migration yet.)
4. **If Running a D6 to D7 Migration:** Run ```drush mi --group=ug_migrate_d6```
5. **If Running a D7 to D7 migration:** Run ```drush mi --group=ug_migrate_d7```
6. **If Running a D6 to D6 migration:** This is not a thing.

## Migrating from Multiple Sources Sites to a Single Destination Site
Treat each source site as a separate migration. Between each migration, do the following:
1. Backup your destination site database (in case things go wrong)
2. Truncate all the migrate_map_ tables in your destination table.
3. Run ```drush mr --group=ug_migrate_d7``` or ```drush mr --group=ug_migrate_d6``` depending on which migration you have just previously run. This step should revert 0 items, but is still necessary so you can move onto the next migration.

From this point you can move onto the next migration as though you were running a single site to single site migration.

## Troubleshooting

### Useful Drush Commands

- **migrate-analyze (maz)**	Analyze the source fields for a migration.
- **migrate-audit (ma)**	View information on problems in a migration.
- **migrate-register (mreg)**	Register or re-register any statically defined migrations.
- **migrate-deregister**	Remove all tracking of a migration
- **migrate-fields-destination (mfd)**	List the fields available for mapping in a destination.
- **migrate-fields-source (mfs)**	List the fields available for mapping from a source.
- **migrate-import (mi)**	Perform one or more migration processes
- **migrate-mappings (mm)**	View information on all field mappings in a migration.
- **migrate-messages (mmsg)**	View any messages associated with a migration.
- **migrate-reset-status (mrs)**	Reset a active migration's status to idle
- **migrate-rollback (mr)**	Roll back the destination objects from a given migration
- **migrate-status (ms)**	List all migrations with current status.
- **migrate-stop (mst)**	Stop an active migration operation
- **migrate-wipe (mw)**	Delete all nodes from specified content types

### Useful SQL Queries

In each case, you may need to update the query if there are new content types. The following assume that there are only page, news, events, course outlines, profiles, featured items, and banners in the migration, but that is not always the case.

**Query to select all migrated nodes:** ```select destid1 from migrate_map_ugnews7 union select destid1 from migrate_map_ugpage7 union select destid1 from migrate_map_ugcourseoutline7 union select destid1 from migrate_map_ugprofile7 union select destid1 from migrate_map_ugevent7 union select destid1 from migrate_map_ugfeatureditem7 union select destid1 from migrate_map_ugbanner7 union select destid1 from migrate_map_ugbook7;```

**Query to find url_aliases for a particular set of Node IDs:** ```select * from (select replace(source,'node/','') as replacedSource,alias, pid from url_alias) as tempAlias where tempAlias.replacedSource in (INSERT COMMA-SEPARATED LIST OF NODE-IDs or a query returning node ids HERE);```

### Debug Tips

1. Run ```drush ms``` and check to see if any migrations did not come over fully. In some cases, this is normal (eg. Users will always be one less because it never migrates User 1) however in most cases, the number imported should match the total.

2. If you see a specific migration with issues, run ```drush mmsg [Name of Migration]``` to read the migration messages
3. Ensure the content type you are migrating into is enabled under Structure / Features / UG
4. Check if you need to add the --update option to your migrate import


### Common Errors

####The specified connection is not defined: legacy_d7
1. Ensure your legacy database is defined (as legacy_d7 or legacy_d6) in the settings.php file. 
2. After updating, run ```drush mreg``` to reregister your new settings.
3. If still seeing warnings, run ```drush cc all``` to clear cache just in case.
4. If you are STILL seeing the warnings, you likely have both the ug_migrate_d6 and ug_migrate_d7 modules enabled. Disable the one that you are not using (eg. if it's a D7 to D7 migration, disable the ug_migrate_d7 module using ```drush pm-disable ug_migrate_d6```)
5. Still seeing the warning? Clear cache again (```drush cc all```)

####Class UGUser6Migration no longer exists

1. Run ```drush migrate-deregister --orphans``` to clear out any orphaned migrations.
2. If you still see the warnings, clear cache afterwards with ```drush cc all```

####Integrity Constraint Violation: Duplicate entry moderator (or other role)
```SQLSTATE[23000]: Integrity constraint violation: 1062 Duplicate entry &#039;moderator&#039; for key &#039;name&#039;: INSERT INTO {role} (name, weight) VALUES (:db_insert_placeholder_0, :db_insert_placeholder_1); Array ( [:db_insert_placeholder_0] =&gt; moderator [:db_insert_placeholder_1] =&gt; 11)(/var/www/html/aoda.web.uoguelph.ca/aoda/includes/common.inc:7361) [error]```

1. This shows up if there is an entry (in this case, the moderator role) that you are migrating which already exists on your destination site.
1. Go into your migrate config settings file
2. Map the moderator role to the moderator role in your $roles variable. It will look like this when you're done: 
   ```
        $role_mappings = array(
           'author' => 'author',
           'editor' => 'editor',
           'site manager' => 'site manager', 
           'moderator' => 'moderator',
           'publisher' => 'publisher'
        );
   ```

#### Some Menu Links are not showing up in Main Menu
This occurs when some menu links show, but not others.

1. Ensure the right menu is selected under Structure / Menus / Settings
2. Check to see if the specific menu link is associated with a node OR if it's associated with non-migrated content (eg. views or Page Manager pages are not nodes, but system-generated URLs). The best way to check is to go to the source site and determine what is generating the missing link. Check Views and Page Manager to start. 
3. In any case, if the menu-link is associated with content that was not migrated (possibly because it could not be migrated), create a placeholder page that uses the same URL alias as the missing page. Use the title that the page should have (eg. If on the old site, a page called "Foobar" was generated with a view, call your placeholder node page "Foobar")
4. Add your placeholder page to the menu in the spot where it was missing.
5. You will likely need to check with the client or project manager to determine what should go on this placeholder page or whether a new view or page needs to be generated so that you can link to that instead.

##### Uh oh, the missing link had children and those are all missing!
If a system-generated menu item is missing, all of its children are going to appear as though they are missing too (even if they were migrated. You might see this if migrating a site with a mega-menu.

1. Search for the missing child menu name in the menu_links SQL table. ```SELECT link_path,link_title FROM menu_links where menu_name="main-menu" and link_title like "%Title of Missing Menu Item%";``` -- treat percentage as wildcard and adapt until you find your menu item). This will give you the node ID for the page (which may be called "Stub") whose menu-link is missing.
2. Navigate to the missing page using the node ID you found.
3. Edit the page and make its parent the placeholder you created in the previous section.
4. If the title is Stub, update the title so that it matches what the title SHOULD have been, using the source site as a guide.
5. Save the page
6. You should be able to see the child (and possibly all its children) in the menu now

#### UGBookMenuLinks7 class is ignoring a huge number of items

This occurs when you run the UGBookMenuLinks7 migration, and it shows something like ```Processed 1262 (0 created, 419 updated, 0 failed, 843 ignored)```. This is because (for some reason) UGBookMenuLinks7 shows the total number of menu items, not the total number of book-related menu items. Just confirm that the number of updated items matches the number of items brought over in UGBook7. For example if 419 items were updated in UGBookMenuLinks7, I would want to see ```Processed 419``` in the UGBook7 migration. If that is the case, you can consider this a non-issue.

#### Private files are not being migrated

1. Confirm all your public files have been migrated
2. Navigate to the private folder of your sites folder ie. /sites/uoguelph.ca.SITE/files/private. The next command assumes you are running it from inside the private folder.
3. Copy the private files from your temporary SITE_holder directory into the private directory: ```cp -rp /var/tmp/SITENAME/sites/uoguelph.ca.SITENAME/files/private/* .```
4. Re-run your files migration: ```drush mi UGFile7 --update```
5. If the migration is still not fixed, try updating the $file_arguments 'source_directory' value so it points to ```/var/tmp/SITENAME_holder/sites/uoguelph.ca.SITENAME/files/private```. If the migration is STILL not fixed, try updating the $file_arguments 'source_directory' value so it points to ```/var/tmp/SITENAME_holder/sites/uoguelph.ca.SITENAME/files```

####The file used in the Image field may not be referenced.

This occurs when there is a file associated with a node, but the file is missing an entry in the file_usage table. Typically happens when manually inserting rows into tables associated with file attachments. You'll need to insert an entry into the file_usage table for each entry you've added to a file attachment table. Entry might look like this: ```INSERT into file_usage values (5152,'file','node',1566,1);```

#### Some information in People Profiles migration is not coming through

It's possible that the profile you see on the front-end is connected to the User account instead of a node. In that case, the migrate module is not going to be able to migrate that information because it's connected to a user entity instead of a node entity. 

##### Option A: The Simple Solution
If there are less than 50 or if the following steps appear way too complex for the situation, it may be quicker to just migrate this information manually. Discuss with the rest of the team to determine what the most appropriate method would be before proceeding.

##### Option B: The Tricky Solution
If you have an extreme amount of profiles to migrate (or if you have to perform this migration multiple times), there is a [way to trick the Migrate module into thinking it's migrating a node instead of a user](#the-tricky-solution-for-migrating-users-as-nodes). Again...discuss with the rest of the team before proceeding with this option because it is very complicated. Each legacy database is going to be different.

### The Tricky Solution for Migrating User fields as if they were Node fields

Only use this process if:

the profile information you are trying to migrated is contained in fields associated with a user entity as opposed to a node entity
- you have a TON of profiles to migrate (greater than 100)
- you may have to redo your migration
- you are very comfortable with the Migrate module
- you've talked to your team and they all think this is the way to go

An example of this process is available on the AODA dev server under ~/scripts/migrateUsersAsProfiles folder. Note that the scripted process in that folder is not generic at this time. For now, use it is as a method for understanding what is necessary in order to migrate profiles using this method. If you plan to go forward, copy the entire folder and adapt the scripts so you can use them on your specific site. Note that this process can be very slow without the scripts.

Once complete, you will be able to redo your migration, but you will NOT be able to update the info in the legacy database. That means that once we start this process, whatever's in the legacy database is what gets migrated. Ensure the client is aware of this and arrange a content freeze so that their users are not updating their profiles in the middle of migration.

1. Backup your legacy database. This will be the main database you are working on for the rest of this process.
2. Create a content type called "user_node" (or similar): ```insert into node_type values ('user_node','User Node','node_content','node','','',1,'Title',1,1,0,0,'user_node');```
3. Grab a list of usernames and UIDs: ```SELECT name, uid from users;``` You may need to make this query more specific if only SOME users have profiles and others don't. To do this, find a field that all your chosen users have. Then do: ```select name,uid from users join field_data_field_name where uid=entity_id and status=1 and bundle="user_node" and field_name_value in (select distinct field_name_value from field_data_field_name where bundle='user_node') order by uid;```
4. Grab the highest nid and vid entries in the node table: ```SELECT max(nid) from node;``` then ```SELECT max(vid) from node;``` These numbers will let you determine what your next node IDs will be. Think of these values as $nid and $vid. Also retrieve a Unix timestamp from [Unix Time Stamp](http://www.unixtimestamp.com/)
5. Use this user list and the nid, vid, and timestamp values to build a query for each row of format, starting with next available nid and vid: ```INSERT into node values ([nid], [vid], 'user_node', 'und', '[username]', [uid], 1, [timestamp], [timestamp], 0, 0, 0, 0, 0);``` Remember that you can't insert a new node that has the same nid or vid as an existing node, so you have to increment with each entry. 

   ```
   INSERT into node values (2052,4677, 'user_node','und','username1',7 ,1,1472137920,1472137920,0,0,0,0,0);
   INSERT into node values (2053,4678, 'user_node','und','username2',12 ,1,1472137920,1472137920,0,0,0,0,0);
   INSERT into node values (2054,4679, 'user_node','und','username3',13 ,1,1472137920,1472137920,0,0,0,0,0);
   ```

6. Grab a list of all of your field tables that relate to user (format will likely be ```field_data_field_NAME```). You should know when a table relates to user because a number of entries in the table will have a bundle of "user". Keep this list handy as you will need to us it often.

7. Update each table from your list so that items with bundle set to "user" now have bundle set to 'user_node'. Each query will look like ```UPDATE field_data_field_name SET bundle='user_node' where bundle='user';```

8. Now update the tables from your list so that:
   For EVERY table:
      - each entity_id matches the $nid you just created
      - each revision_id is the $vid for the node you just created

This means if you have 5 tables to update, you will have 10 table update queries for EACH user_node. Queries for one node will look something like the following (only you would need it for every table):
      ```
      UPDATE field_data_field_name SET revision_id=4677 where entity_id=7 and bundle='user_node';
      UPDATE field_data_field_name SET entity_id=2052 where entity_id=7 and bundle='user_node';
      UPDATE field_data_field_name2 SET revision_id=4677 where entity_id=7 and bundle='user_node';
      UPDATE field_data_field_name2 SET entity_id=2052 where entity_id=7 and bundle='user_node';
      ```

Since there will be a ton of queries, the best method for accomplishing this is with a script. 

To use, make a copy of the ~/scripts/migrateUsersAsProfiles/ folder and use that for any future scripting. Run the following query: ```select concat(u.uid,',',nid,',',vid) from node as n join users as u where name=title and type="user_node";``` and paste those results into your copy of 4-update-entityids-script-source (excluding column piping. Ensure there is a new line after the last entry. Check 4-update-entityids-script.sh to make sure the right tables are being referenced (the tables should match the tables that relate to users). Then run ```./4-update-entityids-script.sh > 4-update-entityids```. This should spit out all the queries you need for every row. Check to make sure the right queries are in your generated 4-update-entityids file. Then run ```mysql [database legacy] < 4-update-entityids```

9. Now update the tables from your list so that each entity_type becomes 'node' whereever it's set to 'user' and bundle='user_node'. Samples of this query look like: ```UPDATE field_data_field_name SET entity_type='node' where entity_type='user' and bundle='user_node';```

10. **Associated image field with user_node:** You'll need to associate an image field with user_node. Find a content_type with an image field and copy the field instance. For example, if a content_type called 'featured_profile' has its images stored in a field called 'field_image', you can copy an instance of this field and associate it with user_node.

Retrieve id from ```select max(id) from field_config_instance;``` and add 1; retrieve field_id, field_name, and options from: >>> ```select field_id, field_name, data from field_config_instance where field_name="field_image" and bundle="featured_profile";``` Create query from results and run ```insert into field_config_instance values (<id>,<field_id>,<field_name>, 'node','user_node', <options>, 0);```

11. Retrieve the user profile images: ```select concat(nid,',',vid,',',picture,',', i.width,',',i.height) from users join node as n join image_dimensions as i where picture!=0 and n.type="user_node" and n.title=name and fid=picture;``` Paste this result into your copy of the 8-insert-images-script (copied form  ~/scripts/migrateUsersAsProfiles). Ensure there is a new line after the last entry. Run ```./8-insert-images-script > 8-insert-images```. Check to make sure the right queries are in your generated 8-insert-images file. Then run ```mysql [name of database] < 8-insert-images```

#### Tricky Method for Migrating fields which have no table in the legacy database
[To be inserted -- essentially you have to create the table using the field_data_FIELDNAME format and create an instance of the field in the field_config_instance table, probably the other field_config table as well. Basically mimic how the other fields in the database look. Then insert the data for your new field into its table.]

---
# Post-Migration Steps

## Fixing Stubs
Stub nodes occur when a child menu item is migrated and there is no parent available to take ownership of the child. In this case, a stub page is created to act as the parent of the menu-link until the parent is migrated. If the parent is never migrated (eg. if the link has no associated node), the Stub node remains in the system.

1. For a list of stubs and their menu link title, run: ```SELECT * FROM (SELECT replace(link_path,'node/','') as replacedPath,link_title FROM menu_links) as tempMenulink WHERE tempMenulink.replacedPath in (SELECT nid FROM node WHERE TITLE like "Stub");```
2. Navigate to each of these stubs. See if you can determine what the Stub's name should have been and where it should have appeared in the menu. Since it's a Stub, this may not be possible, so don't worry if it's not obvious yet.
3. Navigate to the source/legacy site.
4. Compare the menus of your source/legacy and destination sites. Each time you find a missing item in the menu, it is likely one of the Stubs you are seeing in this list. See the [Troubleshooting guide on fixing missing menu-links](#some-menu-links-are-not-showing-up-in-main-menu) for guidance.
5. Once you have updated all your stubs, you'll need to update their URL aliases so they match what they used to be. You can do this one-by-one by going into each node and checking the See the guide to [updating URL aliases](#update-url-aliases) for doing this in bulk.

##Update URL Aliases

There are two methods that you can choose from when updating URL aliases. If you just have a few, use the single node method. If there are a lot of nodes to work with, use the multiple nodes method. Both methods assume you have already gone into Admin / Configuration / URL Aliases and updated the URL alias patterns under the Patterns tab. See [Configuring URL Alias Patterns](#configure-url-alias-patterns) for a list of approved URL alias patterns.

###Single Node
1. Edit the node
2. Scroll down to bottom of the page
3. Select URL path settings
4. Ensure "Generate automatic URL alias" is checked
5. Click Save
6. Once you have updated all your URL aliases, find a sample of each type of URL alias (eg. page, news, events, etc.) that you updated and confirm that the URL alias was changed correctly

###Multiple Nodes
This is specifically for bulk updating a ton of nodes where "Generate automatic URL alias" is not checked and each node has an existing URL alias that you need to preserve as a redirect.

####Make a backup of the site
1. ```cd /var/tmp```
2. ```mysqldump [name-of-your-site-database] > BACKUP-FILENAME.sql```

####Update the Pathauto setting for all nodes that you wish to update
1. Go to the database for the site you are updating (ie. ```mysql name_of_database```)
2. If you want to update ALL node URL aliases, run the following command in your mysql database (destination site): ```update pathauto_state set pathauto=1 where entity_type="node";```
   - **Note:** If you want to update only specific node URL aliases, run ```UPDATE pathauto_state set pathauto=1 where entity_id in (COMMA-SEPARATED LIST OF NODE IDS);```
3. Exit mysql (```exit```) and clear the Drupal cache just in case (```drush cc all```).
4. Proceed with either Method 1 or Method 2 depending on your situation.

####Method 1: Update Node Aliases using the Find Content listing page
Use this method if there are only a few hundred or so nodes to update (eg. if you go to the Find Content listing page, and there are only 2 or 3 pages of nodes to update, this method is fine).

1. Navigate to the Find Content page of your site
2. If you need to filter by a particular content type, under "Show Only Items where:", select the content type from the Type dropdown and press Filter.
3. Select all rows by activating the top-most checkbox beside Title. Once checked, all row items on the page should also become checked.
4. Under Update Options, select "Update URL Alias" and press "Update"
5. Scroll to the bottom of the page and select the next available page of your results (eg. if you are on page 1, select page 2)
6. Repeat steps 3 through 5 until all your results have had their URL aliases updated.
7. Choose a few items from each content type you are updating, and check to make sure the URL aliases have been updated.

####Method 2: Create a View to bulk update a TON of node aliases
Use this method if there are thousands of nodes to update (eg. if you go to the Find Content listing page, and there are more than 9 pages of nodes to update, you might want to go this route instead).

1. Navigate to your site
2. Add [Pathauto patterns](#configure-url-alias-patterns) to Configuration / URL Aliases
3. Enable Views Bulk Operations under Modules
4. Go under Structure / Views (Note: if you do not see Views, got Structure / Features and enable the UG Developer feature). Select Add New View.
5. Give the view a name (eg. Bulk Update URLs) to run a bulk operation. Update Display format to "Unformatted list" of "fields". Delete the number under "Items to display" (so as to display all items). Ensure "Use a pager" is unchecked. Press Continue & edit.
6. Beside FIELDS, select Add. Search for “Bulk operations: Content” and ensure that it is checked. Select "Apply (all displays".
7. You should now be seeing the "Configure field" window. Under “Selected Bulk Operations” ensure “Update node alias” is checked. Select "Apply (all displays)"
8. You should now be looking at the View configuration page again. Under Filter Criteria, remove "Content: Published (Yes)" -- to do this, select the words "Content: Published (Yes)" and select "Remove" in the modal window.
9. Save the view.

####Update all the node aliases
1. Navigate to the view you just created and select "view Page"
2. Under Operations, select "Update node alias"
3. Ensure "select all items on all pages" is checked and then press "Execute". Press "Confirm" on the next page.
4. Once you have updated all your URL aliases, find a sample of each type of URL alias (eg. page, news, events, etc.) and confirm that the URL alias was changed correctly
5. If on a client site, remember to disable UG Developer (under Structure/Features) after your work is complete.

In other words, follow the steps of this [blog](http://www.stevepolitodesign.com/blog/bulk-update-redirects-after-changing-url-pattern-drupal) to create the view and THEN update the database so the checkbox for "Generate automatic URL alias" for each node is checked. Running the view then triggers the node to save the existing alias as a URL redirect, while updating the url alias to match your new pattern.

## Update "private" files in Drupal
In the Drupal file_managed table, when you see "private://" this means the permissions for the file are inherited from the associated node. Whether the file is actually private or not is determined

###Generate a list of all files which have restricted node access
1. Go to your legacy database ```mysql legacy_database_name```
2. ```select nid from node_access where realm="other" and grant_view=0;```
3. If there are any results from this query, share this list of node IDs with the project manager. The project manager and client will need to put together a plan for what to do with these nodes which had limited viewing access on the legacy site.

## Copy files not associated with migration
The migration module will only copy over files that the source database is aware of (ie. files which have an entry in the files_managed table). For the rest of the files, perform an rsync so the files directory is up-to-date. Note that if your source site does not have a public folder inside files, you may have to rsync your source files from files into files/public. Do this BEFORE you change private files into public files.

1. Navigate to your destination files/public directory (/sites/uoguelph.ca.SITE/files/public)
2. Rsync files from your source site files directory into the public folder of this directory

###Change private files to public files
1. Back up your destination database ```mysqldump destination_database > SITENAME-backup.sql```
2. Navigate to your destination database ```mysql destination_database```
3. Update private:// to public:// in the database: ```UPDATE file_managed SET uri=REPLACE(uri,'private://','public://');```
4. Exit mysql ```exit```
5. Move the private files into the public folder: ```mv /var/www/html/aoda.web.uoguelph.ca/aoda/sites/uoguelph.ca.SITE/files/private/* /var/www/html/aoda.web.uoguelph.ca/aoda/sites/uoguelph.ca.SITE/files/public```
6. In your Drupal site, ensure the Scanner (Find and Replace Scanner) module is enabled.
7. Navigate to Find Content / Search and Replace Scanner / Search
8. Ensure "Published nodes only" is not checked. Ensure "Use regular expressions in search" is not checked. Leave other checkboxes in their default state.
9. Search for: ```/system/files/```
10. Check your results to make sure you're targeting the right results.
10. In the Replace field, enter ```/sites/uoguelph.ca.SITE/files/public/```
11. Always check your results to make sure you have not made a mistake.

----

##Switch All Content to Filtered HTML
Both the UG Migrate D6 and D7 modules will migrate content in their original format, after which it will switch to Full HTML as a default format. There is an issue to update this so the default format is Filtered HTML. See [Issue 539](https://github.com/ccswbs/hjckrrh/issues/539) to check status of issue. If issue has not yet been fixed, you will need to perform this fix manually.

1. On the AODA dev server under wsadmin home directory, go to ~/scripts/updateFormatQueries/updateFormat
2. Run ```mysql [name of database] --f < updateFormat``` 
3. Navigate to the site directory and run ```drush cc all`` to clear cache

Note: The force (--f) is so we can skip the lines for features that are not turned on.

##Ensure Twitter API keys are set up
This may have been taken care of by your site install script. If not, see https://trello.com/c/CA0bmkur/13-twitter-setup to set up Twitter.

## Fix URLs for Sites which were previously using Pathologic
1. Login to the legacy site
2. Navigate to /admin/config/content/formats/
3. Select the format being used most frequently by the legacy site (eg. Filtered HTML)
4. Scroll to the bottom and look for "Correct URLs with Pathologic"
5. If there is a list of URLs in the related text box, copy this list
6. On your migrated site, using the Find and Replace Scanner module, search for each of the URLs that had been previously corrected by Pathologic
7. Fix each URL instance (eg. if https://dev.web.uoguelph.ca/SITE/ had been previously corrected by Pathologic, you would replace each instance of https://dev.web.uoguelph.ca/SITE/ with /SITE/)

## Fix any files with spaces in the filename
Until [Issue 571](https://github.com/ccswbs/hjckrrh/issues/571) is fixed, you MAY need to manually fix any inline references to files which have spaces in the file URL, so that the spaces are replaced with %20. Note that these files can be opened by users and appear to act the same way as if there was a %20 in the file URL.

1. Ensure the Find and Replace Scanner is enabled
2. Navigate to /admin/content/scanner
3. Ensure "Use regular expressions in search" is checked and "Published nodes only" is not checked.
4. Use the following regex pattern in **Step 1: Search for** to find file URLs with spaces: ```href\=[\"|\']\/SITENAME\/sites\/uoguelph\.ca\.SITENAME\/files\/public\/([^'][^"]*\s+)```
5. Press Search
6. Take note of each result. Note that any results which say ```Can't display search result due to conflict between search term and internal preg_match_all function.``` may have results as well.
7. If there are many results (eg. more than 20), review with the team/project manager and check if you should still proceed with fixing these filenames. Remember that users can still open the files, so this may be considered a non-issue.
8. If you do decide to fix the issue, do not use the Find and Replace Scanner module to replace each instance. Instead, you will need to manually fix each inline file URL.

## Configure the Site Layout

### Create a sidebar menu
1. Select Add menu block
2. Under Menu, select "<the menu selected by the page>"
3. Under Visibility settings / Pages / Show block on specific pages, select "All pages except those listed"
4. Below "All pages except those listed" type in "<front>"
5. You can then add this menu block as a view pane OR you can add the menu block as a block, provided you have set up the basic page layout to handle blocks.

If you adding your sidebar menu via blocks, you may need to tweak which pages the sidebar menu does not show up on. For example, you may not want the sidebar menu to show up on system-generated URLS such as:
- news
- news/*
- people
- people/*
- events
- events/*
- features
- course-outlines
- course-outlines/*
- faq
- faq/*
- services
- services/*

Navigate to each of these system-generated pages and see if the layout is broken, then tweak either the block visibility or the page layout as necessary.

### Set basic page layout to handle blocks
By default, the AODA Drupal framework provides layouts that include a middle region of 8 columns and a right region of 3 columns with an offset of 1. In order to handle blocks, we need to remove this right region and allow the "Secondary" region of blocks to take over. Prior to doing this step, check with the project manager (or client) to see if the site manager will need the ability to add side-bar content to a specific page. 

1. Navigate to Structure / Pages
2. Select "Edit" on template you wish to edit (for basic page, use the Node template (path: /node/%node))
3. Under Variants, select Content (for basic page, select Page / Content)
4. Select the Cog icon on the Middle region and select "Settings"
5. Update the column size to 12 and press Save
6. Select the Cog icon on the Right region and select "Settings"
7. Update the column size to None.
8. Update the Offset type to None and press Save
9. Select the cog on the Share this page view pane.
10. Select "Remove" and select "Ok" on the "Remove this pane?" alert
11. Press "Update and save"
12. Navigate to Structure / Blocks
13. Search for "View: S1 - Share this page"
14. Set the Region for this block to "Secondary" and press Save blocks

### Set up the homepage
Navigate to your source website and get a sense of what content is showing on the homepage. See if you can display the same content in a way that works well with the new theme. For example, if the client has a slideshow, news, events, and social media on their source site homepage, try and add a front page slideshow (display on front page only), news teaser list (n3), events teaser list (e3) and the Follow Us social media view pane (S3 or S4). Check on other sites and with teammates for layout suggestions.

### Review the migrated site with the team

Prior to handing over the site to the client, review the migrated site with the team. Use this as an opportunity to:

1. Request feedback on the homepage layout
2. Demo the URL aliases
3. Review any unique quirks on the site
4. Review any menu issues
5. Quality assurance

## Turn Client Account Activation Emails back on
1. Under Configuration, select Account Settings. Under Emails / Account activation
2. Ensure "Notify user when account is activated" is checked.

## Remove Any Unnecessary Views Bulk Operations views
1. Go to /admin/structure/views
2. Delete any views that you created during migration to bulk update content