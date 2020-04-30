# ProjectView.js Routing File
## Table of Contents
* [Routing Spec](#routing-h2)
* [Requests](#requests-h2)
* [Additional Functions](#add-func-h2)

## <a name="routing-h2">Routing projectview.js through '/projectview/'</a>
JS File: '/routes/projectview'

Path: '/projectview/'

## <a name="requests-h2">Requests</a>
> **GET '/'**

Contains lots of commented out code, which was probably pushed to api.getDocumentSTatusSite, which it uses now. This gets from Documentpackage. Finally redirects to '/projectsummary'

> **GET '/:id'**

Uses api.getDocumentSite, api.getProjPartnersLeaders, api.getAssignableUsers, api.getWrapUpDoc, api.getProjectPlanDoc, api.getLeadtimeDefaults. Loads the data and renders 'projectview.hbs'

> **GET '/exporPDF/:id'**

Uses api.getDocumentSite, api.getProjPartnersLeaders, api.getAssignableUsers, api.getWrapUpDoc, api.getProjectPlanDoc, api.getLeadtimeDefaults. Renders 'exportPDF' which uses JavaScript and handlebars to create a PDF document.

> **POST '/addItem'**

Uses api.addWorkItem to get a work item. WorkItemPackage

> **POST '/updateItem'**

Updates WorkItemPackage using api.updateWorkItem.

> **POST '/updatesummary'**

Uses api.putUpdateDocument which updates portion of DocumentPackage.

> **POST '/wrapup'**

Uses api.saveProjectWrapUp to update ProjectWrapUpPackage.

> **POST '/plan'**

Uses api.saveProjectPlan to save to ProjectPlanPacakge.

> **USE '*'**

Catches invalid posts requests

## <a name="add-func-h2">Additional Functions</a>
Contains function (copies)
* formatElement
* formatDate
* formatStatus
* isLoggedIn
* isLoggedInPost