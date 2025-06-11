# Application Statuses

## Process State Diagram

The following diagram details the various different statuses that a
given application can have throughout the whole workflow, encompassing
both the Pre-Trip Flow as well as the Post-Trip Flow, and also including
all the possible roles creating their own travel request application.

```mermaid
stateDiagram
  direction TB
  state applicant_creates_application <<choice>>
  state applicant_cancels_application <<join>>
  state n2_reviews_application <<choice>>
  state n1_reviews_application <<choice>>
  state trip_quoted <<choice>>
  state accounts_payable_reviews <<choice>>
  [*] --> applicant_creates_application:Applicant creates application
  Draft --> applicant_cancels_application
  Draft --> First_Revision:Applicant finishes application
  applicant_creates_application --> Draft:Unfinished
  applicant_creates_application --> First_Revision:Finished
  First_Revision --> applicant_cancels_application
  Second_Revision --> applicant_cancels_application
  First_Revision --> n2_reviews_application:N2 reviews application
  n2_reviews_application --> Rejected:Rejects
  n2_reviews_application --> Second_Revision:Approves
  Second_Revision --> n1_reviews_application:N1 reviews application
  n1_reviews_application --> Rejected:Rejects
  n1_reviews_application --> Trip_Quote:Approves
  Travel_Agency_Attention --> applicant_cancels_application
  Trip_Quote --> applicant_cancels_application
  applicant_cancels_application --> Canceled:Applicant/N2/N1 cancels own application
  [*] --> Second_Revision:N2 creates application
  [*] --> Trip_Quote:N1 creates application
  Trip_Quote --> trip_quoted:Trip Quoted
  trip_quoted --> Travel_Agency_Attention:Hotel or flight needed
  trip_quoted --> Trip_Expenses_Verification:No hotel or flight needed
  Travel_Agency_Attention --> Trip_Expenses_Verification
  Trip_Expenses_Verification --> Voucher_Verification
  Voucher_Verification --> accounts_payable_reviews:Accounts Payable Reviews
  accounts_payable_reviews --> Trip_Expenses_Verification:Rejected
  accounts_payable_reviews --> Finalized:Approved
  Canceled --> [*]
  Rejected --> [*]
  Finalized --> [*]
```