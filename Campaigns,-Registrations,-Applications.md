# Contact: Count Campaign Memberships

**Description:**
> Counts the number of campaigns a contact has been involved in. This is not possible with a standard rollup summary field because you can't create one on Contact record to summarize Campaign Member records.

**Objects, Fields, Relationships**

| Fields | Description |
| ------- | -------- |
| Parent Object | `Contact` |
| Child Object | `CampaignMember` |
| Relationship Field |`ContactId` |
| Relationship Criteria (SOQL Query) |n/a |
| Relationship Criteria Fields | n/a |
| Field to Aggregate |`Id` |
| Order By Field | n/a |
| Aggregate Operation | `COUNT` |
| Aggregate Result Field |  `DLRS_CampaignMemberships__c` |
| Calculation Mode | `Realtime`
| Schedule vs Child Trigger | `Child Trigger deployed`

**Variations:**
- You could count only the number of "responded" statuses using SOQL criteria "HasResponded = true"
- If your org standardizes campaign member status options, you could also make counts of memberships in various statuses.
- You could also count specific types of Campaigns, by adding criteria for Campaign Type.

**Contributed By**
Michael Kolodner, [Kolodner.com](https://kolodner.com/)

<!-- Edited by Kathy Waterworth 05/05/2022 -->

# Contact: Campaign of First Donation

**Description**

> This rollup example uses the Nonprofit Success Pack (NPSP), which has a primary campaign source and a primary contact on each opportunity. Rolling up the Campaign (used for the appeal) on a contact’s first donation tells us which appeal they first responded to with a donation.

**Objects, Fields, Relationships**

| Field | Value |
| -------: | -------- |
| Parent Object | `Contact` |
| Child Object | `Opportunity` |
| Relationship Field | `Primary Contact` |
| Relationship Criteria | None |
| Field to Aggregate | `CampaignID` |
| Field to Order By | `CloseDate` |
| Aggregate Operation | `First` |
| Aggregate Result Field | `DLRS_First_Campaign_Supported__c` |
| Calculation Mode | Scheduled |
| Schedule vs Child Trigger | Deploy the Child Trigger, and since this is unlikely to be urgent and would not change after creation, this roll-up is a good fit for scheduling to run with the DLRS calculation scheduler. |

**Preparation**

As currently written, you’d see the Campaign Id rather than the name in the result field, so you might want to create an additional text formula field on Opportunity to show the Campaign Name, and aggregate that field instead. (You can display this field in related lists, and use as an email merge field too, so it’s helpful to have anyway!)

**Variations**

- Identify the campaign for a contact’s most recent gift. All you would need to do is change the Action to Last.

- Show the first or last Campaign on Account instead, using Account as the relationship field.

**Contributed by** Amanda Styles, [Traction on Demand](https://www.tractionondemand.com/)

# Account: First Event Purchased Date

**Description**

> Rolls up the date of the first event that someone in a household has purchased a ticket for.  The ticket record must be active, and the amount paid for the ticket must be greater than $0. This version is specifically for _PatronManager_ users, and summarizes custom Ticket Order Item records, but you could use it for any custom objects that represent tickets or registrations.

**Objects, Fields, Relationships**

| Field | Value |
| -------: | -------- |
| Parent Object | `Account` |
| Child Object | `PatronTicket__TicketOrderItem__c` |
| Relationship Field |`PatronTicket__Account__c` |
| Relationship Criteria (SOQL Query) |`PatronTicket__Status__c = 'Active' AND PatronTicket__EffectiveTicketPrice__c > 0` |
| Relationship Criteria Fields | `PatronTicket__Status__c` `PatronTicket__EffectiveTicketPrice__c` |
| Field to Aggregate |`Event_Instance_As_Date__c` |
| Order By Field | n/a |
| Aggregate Operation | `MIN` |
| Aggregate Result Field |  `DLRS_First_Purchased_Event_Date__c` |
| Calculation Mode | `Process Builder`
| Schedule vs Child Trigger | Run on a schedule every morning at 5am, and don’t deploy the Child Trigger (since there are a lot of other triggers involved in a ticket purchase).  It seems to be fine to have this field updated once a day, as it is mostly used in annual reports. |

**Preparation**

As the Event object comes with only a Date/Time field, I added a formula to show the value just as a Date field for the field that is summarized.

**Variations**

- The Last (or Most Recent) Event Purchased Date - same thing, only with a `Max` action and a different target field.

- Rollup on `Contact` instead of `Account`.  Substitute the parent object with Contact, and adjust the relationship and target fields.

**Contributed by** Caroline Renard, [Data Geeks Lab](https://www.datageekslab.com)