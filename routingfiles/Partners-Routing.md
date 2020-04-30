# Partners.js Routing File
## Table of Contents
* [Routing Spec](#routing-h2)
* [Requests](#requests-h2)
* [Additional Functions](#add-func-h2)

## <a name="routing-h2">Routing partners.js through '/partners/'</a>
JS File: '/routes/partners.js'

Path: '/partners/'

## <a name="requests-h2">Requests</a>
> **GET '/'**

Uses api.getProjPartnersLeaders to load PartnerPackage and ProjectSummaryPackage. Also saves into the latter. Returns results by res.send(results).

> **POST '/getPartnerAssoc'**

Use api.getProjectPartnerLeaders and saves ProjectSummaryPackage while also getting PartnerPackage. Returns JSON.

> **POST '/createPartnerAssoc'**

Updatees  ProjectSummaryPackage with an assocPartners. Returns JSON.

> **POST '/createPartner'**

Uses api.createPartner to save a new PartnerPackge. Returns JSON.

> **POST '/deletePartner'**

Uses api.deletePartner to delet a PartnerPackage. Returns JSON.

> **POST '/getPartner'**

Uses api.getPartner to get a PartnerPackage. Returns JSON.

> **USE '*'**

Catches invalid posts requests

## <a name="add-func-h2">Additional Functions</a>
Contains function (copies)
* formatElement
* formatDate
* formatStatus
* isLoggedIn
* isLoggedInPost
* isLoggedInPostMultiRoles