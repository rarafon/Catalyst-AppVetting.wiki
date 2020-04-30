# Planning.js Routing File
## Table of Contents
* [Routing Spec](#routing-h2)
* [Requests](#requests-h2)
* [Additional Functions](#add-func-h2)

## <a name="routing-h2">Routing planning.js through '/pm/'</a>
JS File: '/routes/planning.js'

Path: '/pm/'

## <a name="requests-h2">Requests</a>
> **GET '/'**

Uses api.getDocumentPlanning to get DocumentPackage, WorkItemPackage, PlanningPackage. Returns the data under projectplanningtool.hbs

> **POST '/deleteitem'**

Uses api.deleteWorkItem to delete WorkItemPackage

> **POST 'additem'**

Uses api.addWorkItem to add a WorkItemPackage.

> **POST '/updaitem'**

Uses api.workWorkItem to update a WorkItemPackage.

> **POST '/updatesummary'**

Runs api.putUpdateDocument and updates DocumentPackage.

> **POST /assessment'**

Uses api.saveAssessmentDocument to save/update AssessmentPackage.

> **USE '*'**

Catches invalid posts requests

## <a name="add-func-h2">Additional Functions</a>
Contains function (copies)
* formatElement
* formatDate
* formatStatus
* isLoggedIn
* isLoggedInPost