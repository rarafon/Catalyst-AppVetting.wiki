# ProjectView.js Routing File
## Routing projectview.js through '/projectview/'
JS File: '/routes/projectview'

Path: '/projectview/'

## Requests
> GET '/'

Contains lots of commented out code, which was probably pushed to api.getDocumentSTatusSite, which it uses now. This gets from Documentpackage. Finally redirects to '/projectsummary'

> GET '/:id'

Uses api.getDocumentSite, api.getProjPartnersLeaders, api.getAssignableUsers, api.getWrapUpDoc, api.getProjectPlanDoc, api.getLeadtimeDefaults. Loads the data and renders 'projectview.hbs'

> GET '/exporPDF/:id'

Uses api.getDocumentSite, api.getProjPartnersLeaders, api.getAssignableUsers, api.getWrapUpDoc, api.getProjectPlanDoc, api.getLeadtimeDefaults. Renders 'exportPDF' which uses JavaScript and handlebars to create a PDF document.

> POST '/addItem'

Uses api.addWorkItem to get a work item. WorkItemPackage

> POST '/updateItem'

Updates WorkItemPackage using api.updateWorkItem.

> POST '/updatesummary'

Uses api.putUpdateDocument which updates portion of DocumentPackage.

> POST '/wrapup'

Uses api.saveProjectWrapUp to update ProjectWrapUpPackage.

> POST '/plan'

Uses api.saveProjectPlan to save to ProjectPlanPacakge.

> USE '*'

Catches invalid posts requests

## Additional Functions
Contains function (copies)
* formatElement
* formatDate
* formatStatus
* isLoggedIn
* isLoggedInPost