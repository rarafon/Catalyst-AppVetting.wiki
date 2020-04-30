# ProjectSummary.js Routing File
## Table of Contents
* [Routing Spec](#routing-h2)
* [Requests](#requests-h2)
* [Additional Functions](#add-func-h2)

## <a name="routing-h2">Routing projectsummary.js through '/projectsummary/'</a>
JS File: '/routes/projectsummary.js'

Path: '/projectsummary/'

## <a name="requests-h2">Requests</a>
> **Commented out POST '/csvExport'**

> **Commented out GET '/file/:name'**

> **POST '/csvExport'**

Logs to console.

> **GET '/'**

Runs api.getProjectsByStatus and api.getSumaryPartners. This gets DocumentPackages and then the PartnerPackages. Finally, it renders '/projectsummary.hbs'

> **POST '/addNote'**

Uses api.postVettingNote to create a VettingNotePackage under a user.

> **POST '/delNote'**

Uses api.removeVettingNote to remove a VettingNotePackage.

> **POST '/updateNote'**

Uses api.updateVettingNote to update a VettingNotePackage.

> **GET '/:id'**

Gets a HighlightPackage, DocumentPackage, VettingNotePackage and then renders it under 'b3-view.hbs'

> **USE '*'**

Catches invalid posts requests

## <a name="add-func-h2">Additional Functions</a>
Contains function (copies)
* formatElement
* formatDate
* formatStatus
* isLoggedIn
* isLoggedInPost