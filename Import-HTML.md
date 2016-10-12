# Prepping Site
1. Ensure Site is installed 
2. Ensure the following modules are turned on:
   * Import HTML
   * Import HTML - Preprocess cleanups
   * Import HTML - Search & Replace 
   * Import HTML - Skip Forms
   * Import HTML - Taxonomy Indexes
   * Import HTML - XPath  Scraping Rules
   * Scanner - Search and Replace

# Getting HTML Files

This module requires the HTML files to be saved on the server. Save under the path:
*/var/www/html/aoda.---.uoguelph.ca/aoda/sites/uoguelph.ca.SITE/files/SITE*

Note: You will likely be under the aoda.web.uoguelph.ca environment when running this migration.

1. If the site is static HTML then rsync or scp the files into the location above
2. If the site is Drupal then you need to use the command:
`wget -np http://www.uoguelph.ca/site`. If the site name is not proceeded by www.uoguelph.ca (eg. www.sitename.ca), you can omit the -np option.

## Useful WGET options
- '-np' or '--no-parent' to avoid ascending to the parent
- '-m' for mirror functionality (turns on recursion, time stamping, 
- '-p' causes Wget to download all the files that are necessary to properly display a given HTML page. This includes such things as inlined images, sounds, and referenced stylesheets.
- '-w 10' to wait 10 seconds between each download. You can update the number if you like. Good for not overloading servers.
- '--random-wait' uses the base wait value (ie. 10 in this case) and causes the time between requests to randomly jump between 0 and double that time (ie. 0 and 20 seconds). Good for situations where sites may automatically block clients who appear to be mirroring the site.
- '-D www.sitename.com' allows you to restrict wget indexing to that specific host

If there are any errors copying to this location then check the permissions and ensure files/ has write privileges.

# Prep Site before Migration

- Ensure URL aliases are set up properly BEFORE migration

# Set Import HTML Settings on Site:

Navigate to:
> Structure/Import HTML Site

1. On the first page that appears, the first text box is "Site Root on Server". Fill this in with the location that you stored the HTML files in the step above. If you followed the example above it would be:
*/var/www/html/aoda.---.uoguelph.ca/aoda/sites/uoguelph.ca.site/files/site/*
Hit the "Next" button at the bottom of the page to save these changes.

If images and documents are *not* in the same folder as the pages being migrated, you will need to migrate these separately. Navigate to the Import HTML UI and select the "Import HTML Site" tab. Under "Select files to import, check "Image" and "Document". Scroll to the bottom of the page and click the Import Files button.

If images and documents are in the same folders as the pages being migrated, immediately hit the back button to return to the previous page.

## Default Setup

Once back, navigate to the Manage Settings tab. Ensure the following are set:
* *Import and content analysis options\>Import template to use\>* simplehtml2simplehtml 
* *Import and content analysis options\>Content Tag ID\>* Type in the element id for the main content area on your source site (eg. if all content is inside <div id="pagetext">...</div>, type in pagetext)
* *Replication Options\>Node Type for new pages\>* Select the node content type you are migrating to (likely Page)
* *Replication Options\>Default Input Filter\>*Select Filtered HTML
* *Replication Options\>URLs and Linking\>* Trim suffixes, Legacy Aliases, Try to relink Files by discarding suffixes (checked on)
* *Replication Options\>Menu Settings\>* For news and events, uncheck "Add each page to menu"
* *Replication Options\>Data Mapping Rules\>Field Mapping*  
    * content-> field_page_body  
    * bodycopy -> field_page_body  
    * pagecontent -> field_page_body
    * Assuming a migration into pages where the body content can be found in an element called "content", "bodycopy" or "pagecontent".) Remember to update these mappings when migrating into a different content type (eg. field_event_body)

Note: Leave all other option as their defaults 

## Setting Up Site-specific Import Profiles

If you have a profile that has specific field mappings, on the Manage Settings page, select New and set up a new profile for that specific migration. For example, the events pages might have different element IDs than the news pages of a source site, so you may want to set up different import profiles.

## Setting Up Site-specific Templates

On the server, navigate to /sites/all/modules/import_html/templates. Make a copy of the simplehtml2simplehtml.xsl file and give it a unique name (eg. ug-YOUR-SITE-NAME.xsl). You can now edit this file to scrape particular bits of data (eg. the title) Once done, return to the Import HTML UI and select your template instead of simplehtml2simplehtml under *Import and content analysis options*.

# Set Imported Directory Permissions

This is a weird step that is crucial. The import module moves all files into the folder *files/public/imported/* and if this directory does not exist it will create it. When the module creates this directory it does not have the proper permissions, and since the module has created it, the owner is apache not wsadmin. 

To fix this issue, prior to starting the migration manually create the folder *files/public/imported* directory and ensure the proper write permissions are given (`chmod -R u+w imported`)


# Running the Migration

The migration should be run from the command-line, with the command `drush import-html subgroup`. This should be ran from the path you have designated as the site root in earlier steps. The subgroup is the folder of html files within the main folder of the html files that was brought over. For example if the old site had the following structure:

> site/  
> home.html  
> ---- contact/  
> ---- ---- contact_us.html  
> ---- ---- other_page.html  
> ---- undergrad/  
> ---- ---- page1.html  
> ---- ---- page2.html  

In this case, the two sub-groups would be contact and undergrad. This migration would then be:
`drush import-html contact/`  
`drush import-html undergrad/`

This will migrate all the pages in the sub-folder and will create a menu with that name.

# Post Migration

##NOTE:  
Next import-html migration, check if not deleting the redirects, just the aliases removes the infinite loops, and lets us skip some steps.

##URL Redirects
This module creates redirects for each page that comes over, which will cause infinite loops. Go to *Configuration>URL Redirects* and select all the redirects and delete them.

##Fix URL Aliases  
This fix was necessary when URL aliases were not properly set up as part of the AODA template. In that case, all pages were set to /content/[node-title]. To fix this situation, you would need to delete the generated aliases that have the form "content/" or "*.html" as the user can only change the most recent URL alias, which may not allow them to change the current alias. To fix this issue:  
1. If the old site was drupal then run `delete from url_alias where alias like "content\/%" or alias like "%.html";`  
2. If the old site was html then you need to convert the *.html aliases into redirects  
    -Get list of all *.html aliases by running something like `select * from url_alias where alias like '%.html'`  
    -Make a csv file with the following columns: From URL, To URL, Redirect Status, Language  
    -Use the path_redirect_import old aliases of format  

##Links
This module does not handle the multi-site installation gracefully, and needs some link reworking to ensure they still work. There are two types of links that need reworking: the image/files links, and the links to other pages on the site.

###Image/File Links
Most that we have encountered look like this when they come through:
`/sites/uoguelph.ca.SITE/files/public/imported/...`

They are missing the site name before the /sites/ in the URL. To fix this simply bring up the Scanner Search and Replace module and use the following:  
  
**Search** /sites/uoguelph.ca.SITE/files/public/imported/  
**Replace** /SITE/sites/uoguelph.ca.SITE/files/public/imported/

This should fix the links to the images and the files. If they still don't work see the troubleshooting section.


###Links to the same Site

These are a little trickier to fix as the links are changed to link to the static html page that gets moved to the imported directory. Use the following, ensuring that the "Use Regular Expressions" is checked off:  

**Search** ([A-Z-]{1,})(\/sites\/uoguelph.ca.[A-Z-]{1,}\/files\/public\/imported)([A-Z\/_]{1,})(.shtml)  
**Replace** \1\3

If the pages are brought over as something other than .shtml then change accordingly.

###Changing from unfiltered HTML to filtered HTML
If you did not set all pages to "Filtered HTML" in the Import HTML profile prior to migration, you may need to go back and fix your previously migrated pages. This step is vital as the client won't be able to edit any unfiltered html page.
Recommend making a backup or doing this on a copy of the site prior to doing it on the actual site.

1. Use Find and Replace Scanner module (scanner) to find all instances of "\n" with regular expression search turned on.
2. Replace all instances of "\n" with blank (nothing).
3. Check your pages to ensure they are showing the way you would like them to (eg. no line breaks inserted)
4. If you know all the fields with formats that you have to update, you can skip the next step. Otherwise, on your server, switch to mysql and type ```use information_schema;``` then type ```SELECT table_name, column_name from COLUMNS where table_schema='your-database-name' and column_name LIKE "%format%";``` This will give you a list of tables that you may need to update. Some system tables (eg. date_formats, filter, etc.) you can ignore because they are unrelated to your data fields.
5. For each table and corresponding field, run the following: ```update sample-table set sample-format-column='filtered_html' where sample-format-column='unfiltered_html';```
6. Leave mysql and run drush cc all

# Troubleshooting

Here are some of the weird things you may encounter:

* **Images won't show up even after fixing the links and ensuring the proper permissions:** One of the weird causes of this issue is when the files that are imported have spaces in the name. The module strips these spaces and replaces them with underscores, but doesn't update the links. If any links have %20 in them, this is most likely the reason. To fix this, use the search and replace module to change the "%20" to "_".

* On a more broad note, the module does not handle any % in links well. If files on the server have % in them, try and remove them and see if that works.

* **Something messed up and I need to roll-back:** To our knowledge there is nothing like `drush mr` so to "rollback" the site simply select all the pages in "find content" and then delete all the pages 

# Resources

1. Guidebook - https://www.drupal.org/node/46013#Guide