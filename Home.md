# Overview

## Direct database access

The vast majority of your data lives in a cloudant database.  You are free to consume and modify your data as you see fit, but keep in mind that you might break your Marvin or lose data.  I recommend making a backup before you start as well as regular backups (perhaps using the Desktop app).  [Get started with database access](https://github.com/amazingmarvin/MarvinAPI/wiki/Database-Access). 

## Marvin's API

Marvin also has its own API:

* access/modify data that doesn't live in the cloudant database like time tracking, habits
* potentially easier to use than the couchdb API
* possible from javascript/bookmarklets due to CORS

[Get started with Marvin API](https://github.com/amazingmarvin/MarvinAPI/wiki/Marvin-API).

# Webhooks

Webhooks are used to notify your service that something happened in Marvin.  This might be useful for creating web integrations or for starting the disco light whenever you complete a project.

COMING SOON.

# Stability

Marvin's API and data formats are subject to change.  Each API endpoint is marked with a rough estimate of how stable it is.  I will try not to break things, but it's hard to predict future developments!

# Credentials

Don't share your credentials as they will give others access to your data.  The `API_TOKEN` is safer to share since it only allows others to create tasks on your behalf.  But still, only share it with those you trust not to abuse it as the creation of many tasks could cause your Marvin to run very slowly, or could cause your account to be restricted due to perceive abuse.

To access your couchdb database, use the credentials found in the API strategy.  You can also find them [here](https://app.amazingmarvin.com/pre?api).

To access Marvin's growing API surface, use the `API_TOKEN` or `FULL_ACCESS_TOKEN` found in the API strategy.  You can also find it [here](https://app.amazingmarvin.com/pre?api).  The `API_TOKEN` only lets you create new tasks, whereas 

# Rate limits

Please do not use the API to create more than 1 item per second.  Please do not use the API to do more than 1 query each 3 seconds.  Please do not create 1 item every second until your database is gigantic, etc.  Your API access or account may be restricted if you abuse the API.