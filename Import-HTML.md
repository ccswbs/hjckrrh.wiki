# Prepping Site
1. Ensure Site is installed 
2. Ensure the following modules are turned on:
* Import HTML
* Import HTML - Preprocess cleanups
* Import HTML - Search & Replace 
* Import HTML - Skip Forms
* Import HTML - Taxonomy Indexes
* Import HTML - XPath  Scraping Rules


# Getting HTML Files

This module requires the HTML files to be saved on the server. Save under the path:
*/var/www/html/aoda.client.uoguelph.ca/aoda/sites/uoguelph.ca.SITE/files/SITE*

1. If the site is static HTML then rsync or scp the files into the location above
2. If the site is Drupal then you need to use the command:
`wget -np http://www.uoguelph.ca/site`

If there are any errors copying to this location then check the permissions and ensure files/ has write privileges.

# Set Settings on Site:

Navigate to:
> Structure/Import HTML Site

1. On the first page that appears, the first text box is "Site Root on Server". Fill this in with the location that you stored the HTML files in the step above. If you followed the example above it would be:
*/var/www/html/aoda.---.uoguelph.ca/aoda/sites/uoguelph.ca.site/files/site/*
Hit the "Next" button at the bottom of the page to save these changes, but immediately hit back.

2. Once back, navigate to the Manage Settings tab. Ensure the following are set:
* *Import and content analysis options\>Import template to use\>* simplehtml2simplehtml 
* *Replication Options\>URLs and Linking\>* Trim suffixes, Legacy Aliases, Try to relink Files by discarding suffixes (checked on)
* *Replication Options\>Data Mapping Rules\>Field Mapping*  
    * content-> field_page_body  
    * bodycopy -> field_page_body  
    * pagecontent -> field_page_body  
    * (Assuming a migration into pages)  

Note: Leave all other option as their defaults 
 

# Set Imported Directory Permissions

This is a weird step that is crucial. The import module moves all files into the folder *files/imported/* and if this directory does not exist it will create it. When the module creates this directory it does not have the proper permissions, and since the module has created it, the owner is apache not wsadmin. 

To fix this issue, prior to starting the migration manually create the folder *files/imported* directory and ensure the proper write permissions are given (`chmod -R u+w imported`)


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

# Post Migration
##URL Redirects
##Links

# Troubleshooting