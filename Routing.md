# Routing
## Table of Contents
* [Routing index.js through '/'](#indexjs-h2)
* [Routing test.js through '/test/'](#testjs-h2)
* [Routing view.js through '/view/'](#viewjs-h2)
* [Routing edit.js through '/edit/'](#editjs-h2)
* [Routing leadtime.js through '/leadtime/'](#leadtimejs-h2)
* [Routing task.js through '/tasks/'](#taskjs-h2)
* [Routing appform.js through '/application/'](#appformjs-h2)
* [Routing vettingworksheet.js through '/vettingworksheet/'](#vettingworksheetjs-h2)
* [Routing regUser.js through '/user/'](#reguserjs-h2)
* [Routing site.js through '/site/'](#sitejs-h2)
* [Routing planning.js through '/pm/'](#planningjs-h2)
* [Routing projectsummary.js through '/projectsummary/'](#projectsummaryjs-h2)
* [Routing partners.js through '/partners/'](#partnerjs-h2)
* [Routing projectview.js through '/projectview/'](#projectviewjs-h2)


## <a name="indexjs-h2">Routing index.js through '/'</a>
JS File '/routes/index.js'

Path '/'

### Requests
> GET '/'

Renders index hbs page

## <a name="testjs-h2">Routing view.js through '/test/'</a>
JS File '/routes/test.js'

Path: '/test/'

Test pages to get documents, highlights

## <a name="viewjs-h2">Routing view.js through '/view/'</a>
JS File '/routes/view.js'

Path: '/view/'

### Requests
> POST '/csvExport'

Non-working page. Actual code is commented out. Originally used for exporting to CSV

> GET '/'

Uses vetting.hbs. Vetting page to view all applications in a single table

> POST '/addNote'

Uses api.postVettingNote, which adds a vetting note to the database. Uses Schema VettingNotePackage

> POST '/delNote'

Deletes a vetting note. Uses api.removeVettingNote

> POST '/updateNote'

Uses api.UpdateVettingNote. Updates vetting note

> POST '/addProjectNote'

Adds project note, which uses schema ProjectNotePackage

> POST '/delProjectNote'

Deletes project note using api.removeProjectNote

> POST '/updateProjectNote'

Updates project note using api.updateProjectNote

> GET '/:id'

Views an application

> USE '*'

Routes invalid post requests

### Additional Functions
Contains functions (it's own copy) 

* formatDate: formats date from mongoDB into a formatted string, 
* formatStatus: Changes status from property of an entity into a formatted string to display, eg 'discuss' to 'On Hold – Pending Discussion', 
* isLoggedIn,
* IsLoggedInPost

## <a name="editjs-h2">Routing edit.js through '/edit/'</a>
JS File: '/routes/edit.js'

Path: '/edit/'

### Requests
> POST '/highlight/:id'

Edits highlight features of highlightPackage schema and uses api.toggleHighlight

> POST '/:id'

Highlights a single data property using api.putUpdateDocument

> POST '/project/:id'

Handles  single data highlight for a project using api.putUpdateProject

> POST '/work/:id'

Updates WorkItemPackage using api.putUpdateWork

> POST '/customnote/:id'

Saves a custom checklist note using api.saveCustomChecklist and ProjectPlanPackage schema.

> POST '/putUpdatePartner/:id'

Updates partner package using PartnerPackage scehma and api.putUpdatePartner. 

> POST '/array/:id'

Updates elements in an array. Uses api.putUpdateArray and updates all the fields specified there to DocumentPackage schema.

> POST '/address/:id'

Updates Address component DocumentPackage from req.body fields.

> POST '/name/:id'

Updates Name component DocumentPackage from req.body fields.

### Additional Functions
Contains functions (own copy)
* isLoggedIn,
* isLoggedInPost: checks if admin or vetting agent
* isLoggedInWork: Checks if user is project management,
* isLoggedInProjectRole: checks if user is project management role

## <a name="leadtimejs-h2">Routing leadtime.js through '/leadtime/'</a>

JS File: “/routes/leadtime.js'

Path: '/leadtime/'

### Requests
> GET '/'

Gets lead time from LeadTimeDefaults schema using api.getLeadTimeDefaults

> POST '/'

Creates lead time from LeadTimeDefaults schema using api.setLeadTimeDefaults

### Additional Functions
Contains functions (own copy)
* isLoggedIn,
* isLoggedInPost: checks if admin or vetting agent

## <a name="taskjs-h2">Routing task.js through '/tasks/</a>
JS File: '/routes/task.js'

Path: '/tasks/'

### Requests
> GET '/'

Maps out IDs of ProjectPlanPackage owned tasks and open tasks and renders the usertasks handlebar page. The page is working, but I couldn't find a link anywhere from the site to access this portion.

### Additional Functions
Contains function copies of 
* isLoggedIn,
* isLoggedInPost

## <a name="appformjs-h2">Routing appform.js through '/application/'</a>
JS File: '/routes/appform'

Path: '/application/'

### Requests
> GET '/add'

Renders applicationform.hbs, which is the application form that people use to sign up for the program.

> GET '/success'

Renders to applicationsuccess.hbs, the success page.

> GET '/show'

Loads all Application model (still unclear what that is or where it's being access from). Renders rest-list and basically gives it dummy data.

> GET '/show-all'

Loads all Application model (comments say documentas) and returns it as JSON.

> GET '/helper-last-name'

Uses Application.findLastName and then returns result as JSON.

> POST '/insert_user'

Logs to console some values, but doesn't do anything.

### Additional Functions
Contains a copy of function
* isLoggedIn

## <a name="vettingworksheetjs-h2">Routing vettingworksheet.js through '/vettingworksheet/'</a>
JS File: '/routes/vettingworksheet.js'

Path: '/vettingworksheet/'

### Requests
> GET '/:id'

Loads the vetting worksheet. Loads DocumentPackage, VettingNotePackage, FinPackage, WorkItemPackage, highlightPackage. Then, it formats the data and loads it to page b3-worksheet-view with res.render.

> GET '/exportPAF/:id'

Loads the documents to 'exportPAF.hbs' which contains js files and actual JavaScript to load the files into PDF.

Uses api.getDocumentSite, api.getProjPartnersLeaders, api.getAssignableUsers, api.getWrapUpDoc, api.getProjectPlanDoc, api.getLeadtimeDefaults,

> GET '/exportHandle/:id'

Loads documents and data to 'exportPAF.hbs'.
Uses api.getDocumentSite, api.getProjPartnersLeaders, api.getAssignableUsers, api.getWrapUpDoc, api.getProjectPlanDoc, api.getLeadtimeDefaults,

> Commented out POST '/cvsExports'

> POST '/csvExports'

Additional section (not commented out). Just console logs

> GET '/file/:name'

Console logs. Commented out sections of code.

> POST '/servicearea'

Uses api.updateService and sends results in res.jsons (no status). Api.updateService updates DocumentPackage.

> POST '/additem'

Uses api.addWorkItem, which creates a new WorkItemPackage.

> POST '/deleteitem'

Uses api.deleteWorkItem, which deletes the WorkItemPackage.

> POST '/updateitem'

Uses api.updateWorkItem, which updates WorkItemPackage.

> POST '/financialForm'

Uses form api.updateFinance, which is also updating WorkItemPackage.

> POST '/displayYear'

Uses api.getDocsByYear. Filters DocumentaPackage by the year and then returns it. Finally, it returns the results via res.json.

> Uses '*'

Filters invalid POSTS requests.

### Additional Functions
Contains functions (copies of)
* isLoggedIn,
* isLoggedInPost,

## <a name="reguserjs-h2">Routing regUser.js through '/user/'</a>
JS File: '/routes/regUser.js'

Path: '/user/'

### Requests
> GET '/register'

Uses api.getUserRoles to get the user roles. Returns the newuserform.hbs to user.

> POST '/registeruser'

Uses api.postUser to create an user account

> GET '/userSuccess'

Renders '/' (?)

> GET '/userList'

Uses api.getUsers to get the users and then loads it into uselist.hbs.

> GET '/editUser'

Renders 'useredit.hbs'

> POSTS '/editUser'

Uses api.updateUser to update the user account and then runs res.json of the result.

> GET '/editUser'

Runs api.findUser to get an user account and then renders 'adminuseredit.hbs'

> POST '/editUser'

Runs api.updateUser to update user account and returns results as JSON.

> POST '/editUserRoles'

Checks that it's an admin account and then uses api.updateUserRoles to update the user role of an account. Returns as JSON.

> POST '/changePassword'

Uses api.updatePassword  to change the password for an account. 

> GET '/login'

Gets the login page 'userloginform.hbs'

> POST '/login'

Authenticates the account and redirects depending on results ('/' if success, login if failure).

> GET '/logout'

Logs the user with req.logout() and then redirects to the login page.

> USE '*”

Catches post requests.

### Additional Functions
Contains copies of functions
* isLoggedIn,
* isAdmin,
* isLoggedInPost

## <a name="sitejs-h2">Routing site.js through '/site/'</a>
JS File: '/routes/site.js'

Path: '/site/'

### Requests
> GET '/'

Uses api.getDocumentSTatusSite to get the DocumentPackages that have the site status. Then, it loads the page to 'siteassessment.hbs'

> GET '/:id'

Uses api.getDocumentSite and api.getProjPartnersLeaders to get the partners and the document of that id. Loads the page to siteassessment.hbs

> POST '/addItem'

Uses api.addWorkItem to add a work item. Returns JSON.

> POST '/updateItem'

Uses api.updateWorkItem to update.

> POST '/updatesummary'

Uses api.putUpdateDocument to update DocumentPackage.

> POST '/assessment'

Uses api.saveAssessmentDocument. This updates AssessmentPackage.

> USE '*'

Catches invalid posts requests.

### Additional Functions
Contains function (actual copy)
* formatDate,
* formatStatus,
* isLoggedIn,
* isLoggedInPost

## <a name="planningjs-h2">Routing planning.js through '/pm/'</a>
JS File: '/routes/planning.js'

Path: '/pm/'

### Requests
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

### Additional Functions
Contains function (copies)
* formatElement
* formatDate
* formatStatus
* isLoggedIn
* isLoggedInPost

## <a name="projectsummaryjs-h2">Routing projectsummary.js through '/projectsummary/'</a>
JS File: '/routes/projectsummary.js'

Path: '/projectsummary/'

### Requests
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

### Additional Functions
Contains function (copies)
* formatElement
* formatDate
* formatStatus
* isLoggedIn
* isLoggedInPost

## <a name="partnerjs-h2">Routing partners.js through '/partners/'</a>
JS File: '/routes/partners.js'
Path: '/partners/'

### Requests
> GET '/'

Uses api.getProjPartnersLeaders to load PartnerPackage and ProjectSummaryPackage. Also saves into the latter. Returns results by res.send(results).

> POST '/getPartnerAssoc'

Usese api.getProjectPartnerLeaders and saves ProjectSummaryPackage while also getting PartnerPackage. Returns JSON.

> POST '/createPartnerAssoc'

Updatees  ProjectSummaryPackage with an assocPartners. Returns JSON.

> POST '/createPartner'

Uses api.createPartner to save a new PartnerPackge. Returns JSON.

> POST '/deletePartner'

Uses api.deletePartner to delet a PartnerPackage. Returns JSON.

> POST '/getPartner'

Uses api.getPartner to get a PartnerPackage. Returns JSON.

> USE '*'

Catches invalid posts requests

### Additional Functions
Contains function (copies)
* formatElement
* formatDate
* formatStatus
* isLoggedIn
* isLoggedInPost
* isLoggedInPostMultiRoles

## <a name="projectviewjs-h2">Routing projectview.js through '/projectview/'</a>
JS File: '/routes/projectview'

Path: '/projectview/'

### Requests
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

### Additional Functions
Contains function (copies)
* formatElement
* formatDate
* formatStatus
* isLoggedIn
* isLoggedInPost