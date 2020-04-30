# Site.js Routing File
## Table of Contents
* [Routing Spec](#routing-h2)
* [Requests](#requests-h2)
* [Additional Functions](#add-func-h2)

## <a name="routing-h2">Routing site.js through '/site/'</a>
JS File: '/routes/site.js'

Path: '/site/'

## <a name="requests-h2">Requests</a>
> **GET '/'**

Uses api.getDocumentSTatusSite to get the DocumentPackages that have the site status. Then, it loads the page to 'siteassessment.hbs'

> **GET '/:id'**

Uses api.getDocumentSite and api.getProjPartnersLeaders to get the partners and the document of that id. Loads the page to siteassessment.hbs

> **POST '/addItem'**

Uses api.addWorkItem to add a work item. Returns JSON.

> **POST '/updateItem'**

Uses api.updateWorkItem to update.

> **POST '/updatesummary'**

Uses api.putUpdateDocument to update DocumentPackage.

> **POST '/assessment'**

Uses api.saveAssessmentDocument. This updates AssessmentPackage.

> **USE '*'**

Catches invalid posts requests.

## <a name="add-func-h2">Additional Functions</a>
Contains function (actual copy)
* formatDate,
* formatStatus,
* isLoggedIn,
* isLoggedInPost