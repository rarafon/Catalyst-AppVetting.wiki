# Planning.js Routing File
## Routing planning.js through '/pm/'
JS File: '/routes/planning.js'

Path: '/pm/'

## Requests
> GET '/'

Uses api.getDocumentPlanning to get DocumentPackage, WorkItemPackage, PlanningPackage. Returns the data under projectplanningtool.hbs

> POST '/deleteitem'

Uses api.deleteWorkItem to delete WorkItemPackage

> POST 'additem'

Uses api.addWorkItem to add a WorkItemPackage.

> POST '/updaitem'

Uses api.workWorkItem to update a WorkItemPackage.

> POST '/updatesummary'

Runs api.putUpdateDocument and updates DocumentPackage.

> POST /assessment'

Uses api.saveAssessmentDocument to save/update AssessmentPackage.

> USE '*'

Catches invalid posts requests

## Additional Functions
Contains function (copies)
* formatElement
* formatDate
* formatStatus
* isLoggedIn
* isLoggedInPost