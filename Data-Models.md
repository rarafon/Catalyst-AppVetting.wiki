# Data Models

This page contains a short description of all the models used in the project.

## Table of Contents
* [assessmentPackage.js](#assessmentPackage)
* [documentPackage.js](#documentPackage)
* [finPackage.js](#finPackage)
* [highlightPackage.js](#highlightPackage)
* [leadtimeDefault.js](#leadtimeDefault)
* [partnerPackage.js](#partnerPackage)
* [planningPackage.js](#planningPackage)
* [projectNotePackage.js](#projectNotePackage)
* [projectPlanPackage.js](#projectPlanPackage)
* [projectSummaryPackage.js](#projectSummaryPackage)
* [projectWrapUpPackage.js](#projectWrapUpPackage)
* [rolePackage.js](#rolePackage)
* [userPackage.js](#userPackage)
* [vettingNotePackage.js](#vettingNotePackage)
* [workItemPackage.js](#workItemPackage)


## <a name="assessmentPackage">assessmentPackage</a>

Data for assessments that are done on-site to decide what the job will entail, an estimate, and whether a permit, porta pottie, and/or waste dumpster will be needed.

## <a name="documentPackage">documentPackage</a>

The document that essentially contains all information regarding a particular client. In addition the the appplication, there is also financial, property, house, and project information. This is updated throughout the application process.

It has a relationship with the highlightPackage to highlight any inputs in the application form.

## <a name="finPackage">finPackage</a>

This contains the financial data about the client and has property appID that points to the DocumentPackage that it belongs to.

## <a name="highlightPackage">highlightPackage</a>

Data that is used to store fields in an application form that are "highlighted" or starred.

## <a name="leadtimeDefault">leadtimeDefault</a>

Data that was probably used for an estimation of how long the project will take. I believe that this isn't actually used.

## <a name="partnerPackage">partnerPackage</a>

Model for the partner orgnization information that are stored. This is used during site assessment and the project summary process.

## <a name="planningPackage">planningPackage</a>

Contains the checklists essentially of steps that must be taken before an assessment is complete. I suspect this may not longer be in use. The projectPlanPackage contains most of the info here.

## <a name="projectNotePackage">projectNotePackage</a>
Notes that are created in the project page.

## <a name="projectPlanPackage">projectPlanPackage</a>
Data of the prep work that must be completed before the volunteer work can start. This corresponds to the Planning tab under Project Summary.

## <a name="projectSummaryPackage">projectSummaryPackage</a>
Data corresponding to the Project Summary page. 

## <a name="projectWrapUpPackage">projectWrapUpPackage</a>
The wrap up checklists in the Project Summary page. It tracks all the final steps that must be done before the completion of the work, such as waste dumpster pickup and turning in of receipts.

## <a name="rolePackage">rolePackage</a>
The roles that an user account can have. These are created by the server when it starts up.

## <a name="userPackage">userPackage</a>
User accounts that are created for logging in to the website.

## <a name="vettingNotePackage">vettingNotePackage</a>
Notes that can be created by users while vetting the applications.

## <a name="workItemPackage">workItemPackage</a>
Work items that are created and included during the site assessment. This is the work that must be done for the project.