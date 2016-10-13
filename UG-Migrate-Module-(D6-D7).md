#Introduction

The following guide can assist you with migrating a Drupal 6 or Drupal 7 source site into a Drupal 7 destination site using the UG Migrate D6 and UG Migrate D7 modules (respectively). If information is missing in this wiki, see https://trello.com/c/dpxetsdb/113-running-a-migration for more guidance (eventually all information on the card should be in this guide).

#Pre-Migration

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
Under Configuration, select Account Settings. Under Emails / Account activation ---> uncheck Notify user when account is activated.

## Enable Features
Enable all feature content types that you are planning to migrate into (eg. Page, News, etc.).

Also ensure the following base features are turned on:
- ug_path_breadcrumbs


# Running a Migration

## Drush Commands

# Troubleshooting

## Fixing Stubs