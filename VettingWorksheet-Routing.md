# VettingWorksheet.js Routing File
## Table of Contents
* [Routing Spec](#routing-h2)
* [Requests](#requests-h2)
* [Additional Functions](#add-func-h2)

## <a name="routing-h2">Routing vettingworksheet.js through '/vettingworksheet/'</a>
JS File: '/routes/vettingworksheet.js'

Path: '/vettingworksheet/'

## <a name="requests-h2">Requests</a>
> **GET '/:id'**

Loads the vetting worksheet. Loads DocumentPackage, VettingNotePackage, FinPackage, WorkItemPackage, highlightPackage. Then, it formats the data and loads it to page b3-worksheet-view with res.render.

> **GET '/exportPAF/:id'**

Loads the documents to 'exportPAF.hbs' which contains js files and actual JavaScript to load the files into PDF.

Uses api.getDocumentSite, api.getProjPartnersLeaders, api.getAssignableUsers, api.getWrapUpDoc, api.getProjectPlanDoc, api.getLeadtimeDefaults,

> **GET '/exportHandle/:id'**

Loads documents and data to 'exportPAF.hbs'.
Uses api.getDocumentSite, api.getProjPartnersLeaders, api.getAssignableUsers, api.getWrapUpDoc, api.getProjectPlanDoc, api.getLeadtimeDefaults,

> Commented out **POST '/cvsExports'**

> **POST '/csvExports'**

Additional section (not commented out). Just console logs

> **GET '/file/:name'**

Console logs. Commented out sections of code.

> **POST '/servicearea'**

Uses api.updateService and sends results in res.jsons (no status). Api.updateService updates DocumentPackage.

> **POST '/additem'**

Uses api.addWorkItem, which creates a new WorkItemPackage.

> **POST '/deleteitem'**

Uses api.deleteWorkItem, which deletes the WorkItemPackage.

> **POST '/updateitem'**

Uses api.updateWorkItem, which updates WorkItemPackage.

> **POST '/financialForm'**

Uses form api.updateFinance, which is also updating WorkItemPackage.

> **POST '/displayYear'**

Uses api.getDocsByYear. Filters DocumentaPackage by the year and then returns it. Finally, it returns the results via res.json.

> **Uses '*'**

Filters invalid POSTS requests.

## <a name="add-func-h2">Additional Functions</a>
Contains functions (copies of)
* isLoggedIn,
* isLoggedInPost