# View.js Routing File
## Table of Contents
* [Routing Spec](#routing-h2)
* [Requests](#requests-h2)
* [Additional Functions](#add-func-h2)

## <a name="routing-h2">Routing view.js through '/view/'
JS File '/routes/view.js'

Path: '/view/'

## <a name="requests-h2">Requests</a>
> **POST '/csvExport'**

Non-working page. Actual code is commented out. Originally used for exporting to CSV

> **GET '/'**

Uses vetting.hbs. Vetting page to view all applications in a single table

> **POST '/addNote'**

Uses api.postVettingNote, which adds a vetting note to the database. Uses Schema VettingNotePackage

> **POST '/delNote'**

Deletes a vetting note. Uses api.removeVettingNote

> **POST '/updateNote'**

Uses api.UpdateVettingNote. Updates vetting note

> **POST '/addProjectNote'**

Adds project note, which uses schema ProjectNotePackage

> **POST '/delProjectNote'**

Deletes project note using api.removeProjectNote

> **POST '/updateProjectNote'**

Updates project note using api.updateProjectNote

> **GET '/:id'**

Views an application

> **USE '*'**

Routes invalid post requests

## <a name="add-func-h2">Additional Functions</a>
Contains functions (it’s own copy) 

* formatDate: formats date from mongoDB into a formatted string, 
* formatStatus: Changes status from property of an entity into a formatted string to display, eg 'discuss’ to 'On Hold – Pending Discussion’, 
* isLoggedIn,
* IsLoggedInPost