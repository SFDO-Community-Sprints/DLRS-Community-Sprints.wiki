# Object: Count Attached Files with Certain Text in their Name

**Description**

> Salesforce Files are incredibly useful, but hard to report on. One of the first things you need to figure out in working with them is that the “File” itself is actually a ContentDocument and it is shared onto a record with a ContentDocumentLink. Sometimes you just need to know how many files are connected to a record (or if there are any files at all). This recipe counts the number of Files related to a record that have the specific text “resume” somewhere  in the title of the file. So you can use this to determine if a job application has an attached résumé or not. Replace the name “resume” with something else and you’ve got endless variations available.

**Objects, Fields, Relationships**

| Field | Value |
| -------: | -------- |
| Parent Object | Can be used on any object, standard or custom |
| Child Object | `ContentDocumentLink` |
| Relationship Criteria | `ContentDocument.Title LIKE '%resume%'` |
| Rollup Action | `Count` |
| Field to Aggregate | `Id` |
| Field to Order By | N/A |
| Aggregate Operation | `COUNT` |
| Aggregate Result Field | `DLRS_File_Count__c` |
| Calculation Mode |  `Realtime` |
| Schedule vs Child Trigger |  Deploy the Child Trigger |

**Any test code or other preparations needed**

`Relationship Field = LinkedEntityId` Rollup works fine BUT you CANNOT create this rollup in the UI (you will receive an error)! Instead you have to create the rollup by going directly to the DLRS custom metadata records and creating it there

**Variations**

- In SQL Query: replace "resume" with any appropriate text and potentially move/remove the % symbols.

**Contributed by** Jon LaRosa, [LaRosa Consulting](https://trailblazer.me/id/jonlarosa)

# Contact: Completed Log-a-Call Activities LastYear

**Description:**
> Counts the number of completed log-a-call activities for a contact over the past year.  Was used to get an idea of how many times we were logging a call for a contact to gauge engagement and "high touch".

**Objects, Fields, Relationships**

| Fields | Description |
| ------- | -------- |
| Parent Object | `Contact` |
| Child Object | `Task` |
| Relationship Field |`WhoID` |
| Relationship Criteria (SOQL Query) |`Status='Completed' AND TaskSubtype='Call' AND ActivityDate=LAST_YEAR` |
| Relationship Criteria Fields | `Status, TaskSubtype, ActivityDate` |
| Field to Aggregate |`Id` |
| Order By Field | n/a |
| Aggregate Operation | `COUNT` |
| Aggregate Result Field |  `Completed_Activities_LY__c` |
| Calculation Mode | `Scheduled`
| Schedule vs Child Trigger | Schedule, No Child Trigger.

**Any test code or other preparations needed:**
> You will need to select Aggregate All Rows, since activities get archived (better safe than sorry).

**Variations:**
> Multiple variations for based on record type for task, can also be used to track high value contacts/donors etc to make sure that key people are being touched regularly over time, etc

**Contributed By**
Heath Parks, [North Peak Solutions](https://www.northpeak.com/)

<!-- Kathy Waterworth 05/05/2022  Email: heath.parks@northpeak.com -->