# Opportunity

## Opportunity: Sum of Paid Payments This Financial Year

**Description**

> Rollup all child payment records for an Opportunity if the Payment Status is "Paid" and the Payment Date falls in the current fiscal year.

**Objects, Fields, Relationships**

This rollup example uses the [Nonprofit Success Pack (NPSP)](https://www.salesforce.org/nonprofit/nonprofit-success-pack-new/), which has a child object of Opportunity called Payment (`npe01__OppPayment__c`). There can be multiple payments before an opportunity moves into a fully paid status. The Opportunity field on Payment (`npe01__Opportunity__c`) is the lookup to Opportunity. Payments each have their own Payment Date field (`npe01__Payment_Date__c`) and a checkbox to indicate that they are paid (`npe01__Paid__c`). While this uses NPSP objects and fields as examples, the idea of multiple payments on an opportunity is applicable in many organizations.

| Fields | Description |
| ------- | -------- |
| Parent Object | `Opportunity` |
| Child Object | `npe01__OppPayment__c` |
| Relationship Field | `npe01__Opportunity__c` |
| Relationship Criteria Fields | `npe01__Paid__c, npe01__Payment_Date__c` |
| Relationship Criteria (SOQL Query) | `npe01__Paid__c = True AND npe01__Payment_Date__c = THIS_YEAR` |
| Action | `Sum` |
| Summary Field | `npe01__Payment_Amount__c` |
| Aggregate Field (on the parent object for total) | `Payments_This_Year__c` |

**When to Run**

You are going to actually set two timings for this rollup:
1. Set it to realtime to update as soon as a payment is marked as paid.
2. Also click Schedule Full Calculate (at the top) and have all records recalculated once per month (on the first of the month) so that the relative date filter about the year is kept up to date.

**Variations**
- Use for any child payment or transaction records linked to Opportunity, or for child Opportunities related to a parent Opportunity.
- Create a version for LAST YEAR.
- Unpaid payment records, so you can see outstanding balance.

**Contributor** Jared Henning, [Salesforce.com](https://salesforce.com)

# Contact
## Contact: First Appeal

**Description**

> Identifies the campaign of a contact's first gift.

**Objects, Fields, Relationships**

This rollup example uses the [Nonprofit Success Pack (NPSP)](https://www.salesforce.org/nonprofit/nonprofit-success-pack-new/), which has a primary campaign source and a primary contact on each opportunity.

| Fields | Description |
| ------- | -------- |
| Parent Object | `Contact` |
| Child Object | `Opportunity` |
| Relationship Field | `Primary_Contact__c` |
| Relationship Criteria Fields | [Leave Blank] |
| Relationship Criteria (SOQL Query) | [Leave Blank] |
| Action | `First` |
| Summary Field |`CampaignID` |
| Aggregate Field (on the parent object for total) | `First_Appeal__c` |

**When to Run**

Since this is unlikely to be urgent and would not change after creation, this roll-up is a good fit for an incremental schedule.

**Variations**
- Identify the campaign for a contact’s most recent gift (change Action to Last)

**Contributor** Amanda Styles, [Traction on Demand](https://www.tractionondemand.com)

# Account
## Account: First Event Purchased Date

**Description**

> Rolls up the date of the first event that someone in a household has purchased a ticket for.  The ticket record must be active, and the amount paid for the ticket must be greater than $0.
> 
>This version is specifically for _PatronManager_ users, and summarizes custom Ticket Order Item records, but you could use it for any custom objects that represent tickets or registrations.

**Objects, Fields, Relationships**

| Fields | Description |
| ------- | -------- |
| Parent Object | `Account` |
| Child Object | `PatronTicket__TicketOrderItem__c` |
| Relationship Field |`PatronTicket__Account__c` |
| Relationship Criteria Fields | `PatronTicket__Status__c` `PatronTicket__EffectiveTicketPrice__c` |
| Relationship Criteria (SOQL Query) |`PatronTicket__Status__c = 'Active' AND PatronTicket__EffectiveTicketPrice__c > 0` |
| Action | `Min` |
| Summarize/Aggregate Field |`Event_Instance_As_Date__c` (since the object comes with only a Date/Time field, I added a formula to show this just as a Date field) |
| Order By Field | n/a |
| Aggregate Result Field (on the parent object for total) |  `DLRS_First_Purchased_Event_Date__c` |

**When to Run**

I set this to run as Process Builder, scheduled every morning at 5am.  There are a lot of triggers running in the package when someone buys a ticket, so I did not deploy the child trigger for DLRS.  It seems to be fine to have this field updated once a day, as it is mostly used in annual reports.

**Variations**
- The Last (or Most Recent) Event Purchased Date - same thing, only with a `Max` action and a different target field.
- Run this with Process Builder when the Ticket Order Item is updated, so you don’t need a child trigger, but I think scheduled mode is just fine.
- Rollup on `Contact` instead of `Account`.  Substitute the parent object with Contact, and adjust the relationship and target fields.

**Contributor** Caroline Renard, [Data Geeks Lab.](https://www.datageekslab.com)

# Custom Object
## Calculate Grade Point Average (GPA)

**Description**

> Count all grades and average them to determine Grade Point Average (GPA) for core classes. We only want to calculate the GPA for core academic courses (Math and English).

**Objects, Fields, Relationships**

The School Report Card object has a child object, Grade. The field `GPA_Pts__c` is a formula that translates a letter grade into points on a 4-point GPA scale (leaving pass/fail grades blank). Grades also have a field `Course_Type__c` that is a picklist to choose English, Math, Art, etc. The field `Interim_Final__c` tells us if this is a final grade or an interim report.

| Fields | Description |
| ------- | -------- |
| Parent Object | `School_Report_Card__c` |
| Child Object | `Grade__c` |
| Relationship Field | `School_Report_Card__c` |
| Relationship Criteria Fields | `Course_Type__c` |
| Relationship Criteria (SOQL Query) | `(Course_Type__c = 'Math' OR Course_Type__c = 'English') AND Interim_Final__c = 'Final' AND GPA_Pts__c != null` |
| Action | `Average` |
| Summary Field | `GPA_Pts__c` |
| Aggregate Field (on the parent object for total) | `DLRS_CoreGPA__c` |

**When to Run**

Realtime.

**Variations**

**Contributor** Michael Kolodner, [Kolodner.com](https://kolodner.com)