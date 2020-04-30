# Edit.js Routing File
## Routing edit.js through '/edit/'
JS File: '/routes/edit.js’

Path: '/edit/’

## Requests
> POST '/highlight/:id’

Edits highlight features of highlightPackage schema and uses api.toggleHighlight

> POST '/:id’

Highlights a single data property using api.putUpdateDocument

> POST '/project/:id’

Handles  single data highlight for a project using api.putUpdateProject

> POST '/work/:id’

Updates WorkItemPackage using api.putUpdateWork

> POST '/customnote/:id’

Saves a custom checklist note using api.saveCustomChecklist and ProjectPlanPackage schema.

> POST '/putUpdatePartner/:id’

Updates partner package using PartnerPackage scehma and api.putUpdatePartner. 

> POST '/array/:id’

Updates elements in an array. Uses api.putUpdateArray and updates all the fields specified there to DocumentPackage schema.

> POST '/address/:id’

Updates Address component DocumentPackage from req.body fields.

> POST '/name/:id’

Updates Name component DocumentPackage from req.body fields.

## Additional Functions
Contains functions (own copy)
* isLoggedIn,
* isLoggedInPost: checks if admin or vetting agent
* isLoggedInWork: Checks if user is project management,
* isLoggedInProjectRole: checks if user is project management role