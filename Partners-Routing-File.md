# Partners.js Routing File
## Routing partners.js through '/partners/'
JS File: '/routes/partners.js'
Path: '/partners/'

## Requests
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

## Additional Functions
Contains function (copies)
* formatElement
* formatDate
* formatStatus
* isLoggedIn
* isLoggedInPost
* isLoggedInPostMultiRoles