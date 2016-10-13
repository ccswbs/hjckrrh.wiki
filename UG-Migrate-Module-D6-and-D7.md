#Introduction

The following guide can assist you with migrating a Drupal 6 or Drupal 7 source site into a Drupal 7 destination site using the UG Migrate D6 and UG Migrate D7 modules (respectively). If information is missing in this wiki, see https://trello.com/c/dpxetsdb/113-running-a-migration for more guidance (eventually all information on the card should be in this guide).

#Pre-Migration
The following steps assume that you have already created an empty Drupal destination site using the AODA Drupal framework. You will be migrating into this site from your source Drupal 6 or Drupal 7 site.

## Set Up Files Directory (Public & Private)

1. **Ensure public/private folders exist**: Ensure public and private folders are available in the sites/uoguelph.ca.SITE/files directory. If they are not there, create them.
2. **Update file permissions:** Ensure files (recursively) is owned by wsadmin, grouped under apache, and ensure apache has read and write access (recursively)
3. **Configure public and private folders:** Under Configuration, select File System (under Media) and ensure public and private folders are configured as follows - public: "sites/uoguelph.ca.[sitename]/files/public" and private as "sites/uoguelph.ca.[sitename]/files/private" -- press Save configuration

## Set Up URL Alias patterns

- **Default path pattern:** ```[node:menu-link:parents:join-path]/[node:title]```
- **Banner:** ```content/banner/[node:title]```
- **Course outline:** ```course-outlines/[node:title]```
- **Event:** ```events/[node:field-event-date:value:custom:Y]/[node:field-event-date:value:custom:m]/[node:title]```
- **FAQ:** ```faq/[node:title]```
- **Feature:** ```content/feature/[node:title]```
- **News:** ```news/[node:created:custom:Y]/[node:created:custom:m]/[node:title]```
- **Profile:** ```people/[node:title]```
- **Service:** ```services/[node:title]```

## Turn off Client Account Activation Emails
1. Under Configuration, select Account Settings. Under Emails / Account activation
2. Uncheck Notify user when account is activated.

## Enable Features
1. Enable all feature content types that you are planning to migrate into (eg. Page, News, etc.).
2. If migrating from a Drupal 6 site, enable the UG Migrate D6 module (ensure UG Migrate D7 is disabled).
3. If migrating from a Drupal 7 site, enable the UG Migrate D7 module (ensure UG Migrate D6 is disabled).
3. Ensure the following base features are turned on:
   - ug_path_breadcrumbs

## Bind the LDAP service account
1. Go to Configuration / People / LDAP Configuration / 2. Servers
2. Scroll down to Binding Method and select Service Account Bind
3. Paste "uid=drupalpx,ou=people,o=uoguelph.ca" into DN for non-anonymous search
4. In KeePass search for the "Drupal LDAP User", copy the password and paste into "Password for non-anonymous search" and then scroll down and click "Update"

## Set up Database Legacy Credentials

1. Open the settings.php file in your destination site folder
2. Find the $databases array containing your site's database credentials (eg. name, username, password, host, etc.). It should look like the following:
   ```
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

```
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
      'username' => 'source_database_username',
      'password' => 'source_database_password',
      'host' => 'localhost',
      'port' => '',
      'driver' => 'mysql',
      'prefix' => '',
    ),
  ),
);

```

# Running a Migration

## Drush Commands

# Troubleshooting

## Fixing Stubs