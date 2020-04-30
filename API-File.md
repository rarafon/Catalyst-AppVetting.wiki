# API File
File Path: /controllers/api.js

Description: Helper file used for the Catalyst AppVetting application that contains the middleware functions. It's used in the routing files and routing functions.

## Table of Contents
* [getAllDocuments](#getAllDocuments)
* [getDocumentById](#getDocumentById)
* [getDocumentStatusSite](#getDocumentStatusSite)
* [getDocumentSite](#getDocumentSite)
* [getDocumentPlanning](#getDocumentPlanning)
* [getUsers](#getUsers)
* [getUserRoles](#getUserRoles)
* [findUser](#findUser)
* [getDocumentByStatus](#getDocumentByStatus)
* [getProjectsByStatus](#getProjectsByStatus)
* [getProjectDocuments](#getProjectDocuments)
* [getDocsByYear](#getDocsByYear)
* [postDocument](#postDocument)
* [putUpdateDocument](#putUpdateDocument)
* [putUpdateProject](#putUpdateProject)
* [putUpdateWork](#putUpdateWork)
* [postUser](#postUser)
* [updateUser](#updateUser)
* [updateUserRoles](#updateUserRoles)
* [updatePassword](#updatePassword)
* [createRoles](#createRoles)
* [updateService](#updateService)
* [createPartner](#createPartner)
* [deletePartner](#deletePartner)
* [putUpdatePartner](putUpdatePartner)
* [getPartner](#getPartner)
* [getSummaryPartners](#getSummaryPartners)
* [getProjPartnersLeaders](#getProjPartnersLeaders)
* [setProjPartnersLeaders](#setProjPartnersLeaders)
* [postVettingNote](#postVettingNote)
* [postProjectNote](#postProjectNote)
* [addWorkItem](#addWorkItem)
* [removeVettingNote](#removeVettingNote)
* [removeProjectNote](#removeProjectNote)
* [deleteWorkItem](#deleteWorkItem)
* [updateVettingNote](#updateVettingNote)
* [updateProjectNote](#updateProjectNote)
* [updateWorkItem](#updateWorkItem)
* [saveAssessmentDocument](#saveAssessmentDocument)
* [saveProjectPlanDocument](#saveProjectPlanDocument)
* [saveCustomChecklist](#saveCustomChecklist)
* [updateFinance](#updateFinance)
* [getHighlightsById](#getHighlightsById)
* [toggleHighlight](#toggleHighlight)
* [putUpdateArray](#putUpdateArray)
* [getDocProjectSummaryStatus](#getDocProjectSummaryStatus)
* [saveProjectSummaryStatus](#saveProjectSummaryStatus)
* [getAssignableUsers](#getAssignableUsers)
* [getWrapUpDoc](#getWrapUpDoc)
* [saveProjectWrapUp](#saveProjectWrapUp)
* [getProjectPlanDoc](#getProjectPlanDoc)
* [saveProjectPlan](#saveProjectPlan)
* [getLeadtimeDefaults](#getLeadtimeDefaults)
* [setLeadtimeDefaults](#setLeadtimeDefaults)


## Functions
### <a name="getAllDocuments">api.getAllDocuments</a>
> Parameters: req, res, next

Gets all documents from DocumentPackage and returns it as an array into res.locals.results

### <a name="getDocumentById">api.getDocumentById</a>
> Parameters: req, res, next, req.params.id

Gets a document from DocumentPackage by id and returns it as an object into res.locals.results

### <a name="getDocumentStatusSite">api.getDocumentStatusSite</a>
> Parameters: req, res, next

Aggregates documents from DocumentPackage with status "assess" into results.site and "assessComp" into results.complete. Then, this is saved into res.locals.results. Used for the site assessment page.

### <a name="getDocumentSite">api.getDocumentSite</a>
> Parameters: req, res, next, req.params.id

Gets document from DocumentPackage by ID and saves into results.doc and gets WorkItemPackage with that id into results.work, AssessmentPackage into results.assessment, ProjectNotePackage into results.projectNotes. Results is saved into res.localss.results.

### <a name="getDocumentPlanning">api.getDocumentPlanning</a>
> Parameters: req, res, next, req.params.id

Gets document from DocumentPackage by ID and saves into results.doc and gets WorkItemPackage with that id into results.work, PlanningPlackage into results.planning. Results is saved into res.localss.results.

### <a name="getUsers">api.getUsers</a>
> Parameters: req, res, next

Gets users from UserPackage into results.users as an array and saves the results into res.locals.results.

### <a name="getUserRoles">api.getUserRoles</a>
> Parameters: req, res, next

Gets the user roles from RolePackage and saves that into results.roles as an array. This is saved into res.locals.results.

### <a name="findUser">api.findUser</a>
> Parameters: req, res, next, req.params.id

Gets a user from UserPackage by the id into results.user. This is returned into res.locals.results.

### <a name="getDocumentByStatus">api.getDocumentByStatus</a>
> Parameters: req, res, next

Gets all documents from DocumentPackage and groups it by their status in results.

The groupings are new, phone, documents, discuss, assess, assessComp, withdrawn, withdrawnooa, approval, handle, declined, project, handleToBeAssigned, handleAssigned, handleCompleted, projectUpcoming, projectInProgress,
projectGoBacks, projectCompleted, waitlist. These are the statuses and the resulting arrays that are saved into res.locals.results.

### <a name="getProjectsByStatus">api.getProjectsByStatus</a>
> Parameters: req, res, next

Gets all documents from DocumentPackages by project.status and saved into reuslts.

The statuses are handle, project, handleToBeAssigned, projectUpcoming, handleAssigned, projectInProgress, projectGoBacks, projectCompleted, handleCompleted, nostatus, and completed as arrays. All these are saved into res.locals.results.

### <a name="getProjectDocuments">api.getProjectDocuments</a>
> Parameters: req, res, next

Get documents with status "project" for the current year from DocumentPackage. This is saved into res.locals.projects.

### <a name="getDocsByYear">api.getDocsByYear</a>
> Parameters: req, res, next, req.body.year, req.body.doc_status

Get documents with a given status for the a year from DocumentPackage. This is saved into res.locals.results.

### <a name="getProjectDocuments">api.getProjectDocuments</a>
> Parameters: req, res, next

Get documents with status "project" for the current year from DocumentPackage. This is saved into res.locals.projects.

### <a name="getDocsByYear">api.getDocsByYear</a>
> Parameters: req, res, next, req.body.year, req.body.doc_status

Get documents with a given status ("project" or "unapproved") for the a year from DocumentPackage. This is saved into res.locals.results.

### <a name="postDocument">api.postDocument</a>
> Parameters: req, res, next, req.body

Uses req.body to make a document for DocumentPackage, HighlightPackage, FinancialPackage

### <a name="putUpdateDocument">api.putUpdateDocument</a>
> Parameters: req, res, next, req.body.id, req.body.name, req.body.value

Updates a property in a document of a DocumentPackage by the id.

Result is sent into res.locals.results.

### <a name="putUpdateProject">api.putUpdateProject</a>
> Parameters: req, res, next, req.body.id, req.body.name, req.body.value

Updates a property in a document of a DocumentPackage by the id by a specific name. Need to look at the function to get a sense of what names are used.

Result is sent into resl.locals.results.projects

### <a name="putUpdateWork">api.putUpdateWork</a>
> Parameters: req, res, next, req.body.id, req.body.name, req.body.value

Updates a WorkItemPackage by id.

Result is sent into res.locals.results.item

### <a name="postUser">api.postUser</a>
> Parameters: req, res, next, req.body

Creates a user in UserPackage. Sends 200 status.

### <a name="updateUser">api.updateUser</a>
> Parameters: req, res, next, req.body

Updates a user in UserPackage. Sends 200 status. Either req.body.name is "password" for updating the password or else the entire user will be updated.

### <a name="updateUserRoles">api.updateUserRoles</a>
> Parameters: req, res, next, req.body.Id, req.body

Updates the user from UserPackage by the Id for the user roles in req.body.user_roles. Returns status 200.

### <a name="updatePassword">api.updatePassword</a>
> Parameters: req, res, next, req.body.Id, req.body.oldPass, req.body.newPass

Updates the password of user from UserPackage by the Id. Returns status 200 if successful or 500 if the old password was incorrect.

### <a name="createRoles">api.createRoles</a>
> Parameters: req, res, next

Creates user role strings for initial site deployment. Saves it as RolePackage.

### <a name="updateService">api.updateService</a>
> Parameters: req, res, next, req.body.appId

Updates the service of a document in DocumentPackage. Returns results in res.locals.results.

### <a name="createPartner">api.createPartner</a>
> Parameters: req, res, next, req.body

Creates a partner of PartnerPackage using req.body. Returns status 200.

### <a name="deletePartner">api.deletePartner</a>
> Parameters: req, res, next, req._id

Deletes a partner of PartnerPackage by the id. Returns status 200.

### <a name="putUpdatePartner">api.putUpdatePartner</a>
> Parameters: req, res, next, req.id

Updates a partner of PartnerPackage by the id. Returns status 200 and results into res.locals.results.

### <a name="getPartner">api.getPartner</a>
> Parameters: req, res, next

Getts all partners from PartnerPackage into results.partner and results.count.

Returns into res.locals.results.

### <a name="getSummaryPartners">api.getSummaryPartners</a>
> Parameters: req, res, next

Get partners and leaders associated to a project. This is in results.allPartners, results.pCount, and results.assocPartners. Might not be working.

Results are further divided and then saved into res.locals.results.

### <a name="getProjPartnersLeaders">api.getProjPartnersLeaders</a>
> Parameters: req, res, next, req.params.id or req.body.projectId

Get partners into allPartners, pCount, and assocPartners. Further divided into objects and then returned into res.locals.results.

### <a name="setProjPartnersLeaders">api.setProjPartnersLeaders</a>
> Parameters: req, res, next, req.locals.docId or req.body.projectId

Updates a ProjectSummaryPackage by the ID and saved into results.updateStatus. Returns results into res.locals.results.

### <a name="postVettingNote">api.postVettingNote</a>
> Parameters: req, res, next, req.body.user

Creates a VettingNotePackage for a UserPackage by ID and then results is sent back in noteId and voteAgent.

### <a name="postProjectNote">api.postProjectNote</a>
> Parameters: req, res, next, req.body.user

Creates a ProjectNotePackage for a UserPackage by ID and then results is sent back in noteId and voteAgent.

### <a name="addWorkItem">api.addWorkItem</a>
> Parameters: req, res, next, req.body

Creates a WorkItemPacakge using req.body. Sent back in itemId.

### <a name="removeVettingNote">api.removeVettingNote</a>
> Parameters: req, res, next, req.body.noteId

Removes a VettingNotePackage by noteId.

Sent back in res.locals.results.

### <a name="removeProjectNote">api.removeProjectNote</a>
> Parameters: req, res, next, req.body.noteId

Removes a ProjectNotePackage by noteId.

Sent back in res.locals.results.

### <a name="deleteWorkItem">api.deleteWorkItem</a>
> Parameters: req, res, next, req.body.itemId

Removes a WorkItemPackage by itemId.

Sent back in res.locals.results.

### <a name="updateVettingNote">api.updateVettingNote</a>
> Parameters: req, res, next, req.body.id, req.body.description

Updates a VettingNotePackage by id.

Sent back in res.locals.results.

### <a name="updateProjectNote">api.updateProjectNote</a>
> Parameters: req, res, next, req.body.id, req.body.description

Updates a ProjectNotePackage by id.

Sent back in res.locals.results.

### <a name="updateWorkItem">api.updateWorkItem</a>
> Parameters: req, res, next, req.locals.role, req.body, req.body.id

Updates a WorkItemPackage by id. User role is checked and properties are in req.body.

Sent back in res.locals.results.

### <a name="saveAssessmentDocument">api.saveAssessmentDocument</a>
> Parameters: req, res, next, req.body.applicationId, req.body

Creates or updates an Assessment Package depending on whether it exists already.

Sent back in res.locals.results and status as 200 if found, 500 if not.

### <a name="saveProjectPlanDocument">api.saveProjectPlanDocument</a>
> Parameters: req, res, next, req.body.applicationId, req.body

Creates or updates a ProjectPlanPackage depending on whether it exists already.

Sent back in res.locals.results.

### <a name="saveCustomChecklist">api.saveCustomChecklist</a>
> Parameters: req, res, next, req.body

Creates or updates a ProjectPlanPackage depending on whether it exists already.

Sent back in res.locals.results.plan

### <a name="updateFinance">api.updateFinance</a>
> Parameters: req, res, next, req.body

Creates a FinancialPackage depending on whether it exists already.

Sent back in res.locals.results.fin

### <a name="getHighlightsById">api.getHighlightsById</a>
> Parameters: req, res, next, req.params.id

Gets a HighlightPackage by id.

Sent back in res.locals.results.highlight

### <a name="toggleHighlight">api.toggleHighlight</a>
> Parameters: req, res, next, req.params.id, req.body.name, req.body.value

Toggles a highlight by the id for a HighlightPacakge.

Sent back in res.locals.results

### <a name="putUpdateArray">api.putUpdateArray</a>
> Parameters: req, res, next, req.params.id, req.body.name, req.body.value, req.body.value

Update a name:value pair in a DocumentPackage.

Sent back in res.locals.results.doc

### <a name="getDocProjectSummaryStatus">api.getDocProjectSummaryStatus</a>
> Parameters: req, res, next

Gets all ProjectSummaryPackage. Saved in inner results and sent back in res.locals.results.doc

### <a name="saveProjectSummaryStatus">api.saveProjectSummaryStatus</a>
> Parameters: req, res, next, req.body.applicationId, req.body

Creates or updates an AssessmentPackage by the id and req.body values.

Returned in res.locals.results.assessment

### <a name="getAssignableUsers">api.getAssignableUsers</a>
> Parameters: req, res, next, 

Gets all users that can be assigned tasks (with assign_tasks: true) from UserPackage.

Results are saved into res.locals.assignableUser

### <a name="getWrapUpDoc">api.getWrapUpDoc</a>
> Parameters: req, res, next, req.params.id

Finds a ProjectWrapUpPackage for a project by its id. If it doesn't exists, then it creates one.

Results returned in res.locals.wrapUp.

### <a name="saveProjectWrapUp">api.saveProjectWrapUp</a>
> Parameters: req, res, next, req.body.applicationId, req.body

Creates or updates a ProjectWrapUpPackage for a project by its id. 

Results returned in res.locals.results.projectWrapUp

### <a name="getProjectPlanDoc">api.getProjectPlanDoc</a>
> Parameters: req, res, next, req.body.param.id

Gets a ProjectPlanPackage for a project by its id. 

Results returned in res.locals.plan

### <a name="saveProjectPlan">api.saveProjectPlan</a>
> Parameters: req, res, next, req.body.applicationId, req.body

Creates or updates a ProjectPlanPackage by its ID and req.body for the values.

Results are returned in res.locals.results.plan

### <a name="getLeadtimeDefaults">api.getLeadtimeDefaults</a>
> Parameters: req, res, next

Gets a LeadtimeDefaults, but I don't think it's functioning.

Results are returned in res.locals.leadtime

### <a name="setLeadtimeDefaults">api.setLeadtimeDefaults</a>
> Parameters: req, res, next, req.body

Creates a LeadtimeDefaults.

Results are returned in res.locals.leadtime