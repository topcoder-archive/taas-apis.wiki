#  Welcome to the TaaS - Roles, Scope, Status and permissions wiki

### Permission for TaaS-Api
These permission are already implemented at `taas-app` and `taas-api`

https://github.com/topcoder-platform/taas-apis/issues/72

`Connect` and `TaaS-App` certain roles and scope might  overlapp or need to be streamlined, this discussion  pending.
***
### TaaS member Invite Scopes.

read:project-invites for https://github.com/topcoder-platform/taas-apis/issues/138

write:project-invites - not needed at the moment, but just in case for https://github.com/topcoder-platform/taas-apis/issues/148

read:project-members for https://github.com/topcoder-platform/taas-apis/issues/138

write:project-members for https://github.com/topcoder-platform/taas-apis/issues/148

***
`Candidate Status Mapping`
taas.jobcandidates and rcrm.candidates.status

**Rejected** 
* Topcoder Rejected
* Client Rejected - Screening
* Client Rejected - Interview
* Client Rejected - Interview No Show
* Client Closed Opportunity

**Shortlist**
* Resume Handoff to Client
* Schedule Interview
* Interview Scheduled
* Interview Rescheduled
* Phone Screening Organised
* Shortlist

***


## Job Candidates - recruit CRM Status Mapping

*  taasapp.jobcandidate.status.open  = rcrm.assigned
*  taasapp.jobcandidate.status.shortlist  = rcrm.shortlist 
*  taasapp.jobcandidate.status.selected = rcrm.placed
*  taasapp.jobcandidate.status.rejected = rcrm.rejected


|        | Recruit CRM           | TaaS App | Connect-app |
| ------------- |:-------------:        |      :-----: |:-----: |
|Job creation      | No | No |        Yes      |      No       |
| Candidate assign      | Yes (via Zap)     |   No |     No         |              
| Candidate shortlist | Yes (via Zap)      |  Yes (via Zap)   |   No           |
| Candidate reject | Yes (via Zap)      |  Yes (via Zap)   |   No           |              
| Candidate selected | Yes (via Zap)      |  No   |   No           |  
| ResourceBooking | Yes (via Zap)      |  No   |   No           |              
| TaaS Dashboard  |  No    |  Yes   |   No           |              
