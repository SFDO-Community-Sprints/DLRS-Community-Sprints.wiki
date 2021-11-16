# FundingProgram: Count Applications Submitted

**Description**

> Counts the number of applications submitted for a funding program in the Outbound Funds Package. The rollup uses the Funding Request Status field on Funding Request, so that the total can be shown on the Funding Program record.

**Objects, Fields, Relationships**

| Field | Value |
| -------: | -------- |
| Parent Object | `Funding Program` |
| Child Object | `Funding Request` |
| Relationship Field | `outfunds__FundingProgram__c` |
| Relationship Criteria | `Funding Request Status NOT Draft or Withdrawn` |
| Relationship Criteria Fields | `Funding_Request_Status__c` |
| Field to Aggregate | `Id` |
| Field to Order By | n/a |
| Aggregate Operation | `Count` |
| Aggregate Result Field | `DLRS_TotalSubmittedRequests` |
| Calculation Mode | Realtime |
| Schedule vs Child Trigger | Deploy the Child Trigger |

**Variations**

- For a count of awarded applications only, add a criteria of Funding Request Status = Awarded.

**Contributed by** Serkan Bilgi, [Traction on Demand](https://www.tractionondemand.com/)

# FundingProgram: Sum of Recommended Amount

**Description**

> Calculates total dollars committed to date for a funding program (but not yet awarded) in the Outbound Funds package.  The rollup uses the Recommended Amount fields on Funding Request, so that the total can be shown on the Funding Program record.

**Objects, Fields, Relationships**

| Field | Value |
| -------: | -------- |
| Parent Object | `outfunds__Funding_Program__c` |
| Child Object | `outfunds__Funding_Request__c` |
| Relationship Field | `outfunds__FundingProgram__c` |
| Relationship Criteria | `outfunds__Recommended_Amount__c>0` |
| Relationship Criteria Fields | `outfunds__Recommended_Amount__c` |
| Field to Aggregate | `outfunds__Recommended_Amount__c` |
| Field to Order By | n/a |
| Aggregate Operation | `Sum` |
| Aggregate Result Field | `DLRS_Committed_to_Date__c` |
| Calculation Mode | Realtime |
| Schedule vs Child Trigger |  Deploy the Child Trigger |

**Variations**

- For the sum of dollars awarded, change the Field to Aggregate to: `outfunds__Awarded_Amount__c`

**Contributed by** Sheri Gurock, [The Beker Foundation] (https://thebekerfoundation.org/)
