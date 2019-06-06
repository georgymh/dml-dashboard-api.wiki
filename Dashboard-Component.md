
# Dashboard Component

## Overview
The Dashboard Component is the component where clients manage their repos. 

It consists of a Dashboard UI, a Dashboard API, an Auth Service, and a Database.

## Architecture

![Architecture](https://dagora-public-images.s3.amazonaws.com/DashboardCompomnent-High+Level+%281%29.png)

- The Dashboard UI authenticates the client through the Auth Service, which gives it a JWT Token to use for authorization on all subsequent requests to the Dashboard API
- The Dashboard UI talks to the Dashboard API to create, read, update, and delete data. Data is persisted in the Databases (Dashboard DB and Model Store) 

## Dashboard UI
The Dashboard UI is the user interface where clients manage their repos. From here they can learn about and use Explora.

It is built with React and hosted in S3 at https://beta.dataagora.com. The source code can be found in the [dashboard-ui GitHub repo](https://github.com/DataAgora/dashboard-ui).

## Dashboard API

The Dashboard API is the backend for the Dashboard UI. It supports functions such as:

- Creating a repo (and deploying the latest version of the Cloud Node that will be related to this repo)
- Viewing a list of repos that the logged in user has access to
-  Viewing the details of a singular repo, such as
	- Title, details
	- Cloud Node status
	- Models trained
	- Logs
- Creating API Keys for a repo (automatic upon repo creation)

#### ENDPOINTS
*See Dashboard API's Documentation.*

#### HOSTING
The Dashboard API is built with Python + Flask + Serverless and hosted in AWS Lambda (region: *us-west-1*) at https://mf1cxij8x6.execute-api.us-west-1.amazonaws.com/dev/. The source code can be found in the [dashboard-api GitHub repo](https://github.com/georgymh/dml-dashboard-api).

#### CONTINUOUS INTEGRATION / CONTINUOUS DEPLOYMENT (CI/CD)
There isn't CI/CD for this service yet.

To manually deploy, run `sls deploy` on CLI.

#### SECURITY
All endpoints of the Dashboard API require a JWT Token to be sent in the HTTPS Requests. This token is validated at the very beginning of the request and then the contents are checked whenever appropriate (e.g., the token gets validated to make sure the request comes from a valid user and then the user authenticated through the token is checked to see what permissions they have).

## Auth Service
*Coming Soon*

## Database
*Coming Soon*

## Future Improvements
*Coming Soon*

## Known Issues
*Coming Soon*