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
* * content-> field_page_body
* * bodycopy -> field_page_body
* * pagecontent -> field_page_body
* * (Assuming a migration into pages)

Note: Leave all other defaults 
 