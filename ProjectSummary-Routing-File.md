# ProjectSummary.js Routing File
## Routing projectsummary.js through '/projectsummary/'
JS File: '/routes/projectsummary.js'

Path: '/projectsummary/'

## Requests
> Commented out POST '/csvExport'

> Commented out GET '/file/:name'

> POST '/csvExport'

Logs to console.

> GET '/'

Runs api.getProjectsByStatus and api.getSumaryPartners. This gets DocumentPackages and then the PartnerPackages. Finally, it renders '/projectsummary.hbs'

> POST '/addNote'

Uses api.postVettingNote to create a VettingNotePackage under a user.

> POST '/delNote'

Uses api.removeVettingNote to remove a VettingNotePackage.

> POST '/updateNote'

Uses api.updateVettingNote to update a VettingNotePackage.

> GET '/:id'

Gets a HighlightPackage, DocumentPackage, VettingNotePackage and then renders it under 'b3-view.hbs'

> USE '*'

Catches invalid posts requests

## Additional Functions
Contains function (copies)
* formatElement
* formatDate
* formatStatus
* isLoggedIn
* isLoggedInPost