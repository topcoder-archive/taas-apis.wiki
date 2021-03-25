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

## Job Status

| Status | Description |
|--|--|
| `in-review` | Job is created by the Customer and waiting for the Topcoder staff to approve it. |
| `sourcing` | Job is reviewed by Topcoder staff and we are looking for the resources to fulfill the needs. |
| `assigned` | All the resources needed for the job are assigned. |
| `closed` | Job is completed and not active anymore. |
| `cancelled` | Job is cancelled for some reason **before actual start**. In case even part of the Job is done we should use status `closed`. |

### Job Status Transition Rules

| Alowed Transition from | Status | Allowed Transition to |
|--|--|--|
| `any` → | `in-review` | → `any` |
| `any` → | `sourcing` | → `any` |
| `any` → | `assigned` | → `any` |
| `any` → | `closed` | ❓ → `any` - we can reopen it again, right? |
| `any` → | `cancelled` | ❓ → `any` - we can reopen it again, right? |

## Resource Booking (RB) Status

| Status | Description |
|--|--|
| `in-review` | ❓ - do we need it for RB? |
| `sourcing` |❓ - do we need it for RB? |
| `assigned` | RB is assigned to the job (and can actively work on it). |
| `closed` | RB has completed its work for the Job and is closed (non-active) now. |
| `cancelled` | RB was cancelled together with the Job **before actual start**. In case resource did at least some part of the job, we should use status `closed`. |

### Resource Booking (RB) Transition Rules

| Alowed Transition from | Status | Allowed Transition to |
|--|--|--|
| `any` → (❓ Not allowed if some payment was already done for any WorkPeriod.) | `in-review` | → `any` |
| `any` → (❓ Not allowed if some payment was already done for any WorkPeriod.) | `sourcing` | → `any` |
| `any` → | `assigned` | → `any` |
| `any` → (❓ Not allowed if all payments are not done yet.) | `closed` | ❓ → `any` - we can reopen it again, right? |
| `any` → (❓ Not allowed if some payment was already done for any WorkPeriod.) | `cancelled` | ❓ → `any` - we can reopen it again, right? |

