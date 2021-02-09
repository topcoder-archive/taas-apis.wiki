#  Welcome to the TaaS - Scope, Status and permissions wiki

### Permission for TaaS-Api
https://github.com/topcoder-platform/taas-apis/issues/72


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
