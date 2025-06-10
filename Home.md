# Welcome to the TC3005B.501 wiki!

This was an academic project made by students of group 501 of class TC3005B
at Tec de Monterrey Campus Santa Fe, in collaboration with Ditta Consulting,
our formative partners during the February-June 2025 Semester.

## Core of the project

The project given to us by Ditta Consulting was the recreation of an existing
software portal for managing the entire workflow of managing an organization's
employees' travel request applications. From the creation of such requests up
to the accounting of the expenses financed by the organization and validated
by the applicants during their trips.

### Project Roles

The project considers 5 different roles that users can have in order for the
workflow of a travel request application to be completed successfully:

- **Applicant**: Most basic role.
    - Can create travel request applications. Require authorizations by
        N2 and N1 authorizers.
    - Upload expenses vouchers to validate expenses.
- **N2 Authorizer**: Second-Level autharization role.
    - Can create travel request applications. Requires authorization by
        N1 authorizers.
    - Gives preliminary authorization to applicant travel request
        applications.
    - Upload expenses vouchers to validate expenses.
- **N1 Authorizer**: First-Level authorization role.
    - Can create travel request applications. Requires no authorization.
    - Upload expenses vouchers to validate expenses.
- **Travel Agent**: Flight and hotel reservation role.
    - Mark hotel as reserved.
    - Mark flight as reserved.
- **Accounts Payable**: Accounting role.
    - Define imposed fee for travel request applications.
    - Validate expense vouchers uploaded for validation.

### Basic Workflow

The basic workflow for the processing of a travel request application would be
divided into the following 2 main stages:

1. **Pre-Trip Flow**: Authorization previous to the applicant's trip.
2. **Post-Trip Flow**: Expenses validation during and after the applicant's
    trip.

The Pre-Trip Flow varies depending on the role which creates the application,
basically requiring less reviews in order to authorize a travel request
application depending on the role which authors it. But the Post-Trip Flow
remains basically identical, if not for the role which created the
application.

**Cancellation.** Another thing that is shared between all different application
authors, is that the cancellation policy is identical. And basically can be
summed up as: _Any travel request application can be cancelled while it's still
part of the Pre-Trip Flow_. 

#### Applicant Application

This is the most common use-case for the project. Where a person with the role
of applicant can generate a travel request application. This is basically all
they can do. Generate their travel request applications, and validate their
expenses once their trip has begun.

##### Pre-Trip Flow

The following diagram simply illustrates the flow between the different actors
involved in the approval of a travel request application by an applicant:

```mermaid
sequenceDiagram
    autonumber
    actor Applicant
    actor N2 Authorizer
    actor N1 Authorizer
    actor Accounts Payable
    actor Travel Agent

    alt Draft Application
        Applicant ->> Applicant: Saves Draft Application
    else Finished Application
        Applicant ->> N2 Authorizer: Submits Finished Application
        alt Rejected
            N2 Authorizer ->> Applicant: Rejects First Review
            Note over N2 Authorizer, Applicant: Pre-Trip Flow Finished.
        else Approved
            N2 Authorizer ->> N1 Authorizer: Approves First Review
            alt Rejected
                N1 Authorizer ->> Applicant: Rejects Second Review
                Note over N1 Authorizer, Applicant: Pre-Trip Flow Finished
            else Approved
                N1 Authorizer ->> Accounts Payable: Approves Second Review
                alt Requires No Hotel or Flight
                    Accounts Payable ->> Applicant: Attends Request
                else Requires Hotel or Flight
                    Accounts Payable ->> Travel Agent: Attends Request
                    Travel Agent ->> Applicant: Attends Request
                    Note over Travel Agent, Applicant: Pre-Trip Flow Finished.
                end
            end
        end
    end
```

##### Post-Trip Flow

The following diagram simply illustrates the flow between the different actors
involved in the expenses validation of a travel request application by an
applicant:

```mermaid
sequenceDiagram
    autonumber
    actor Applicant
    actor Accounts Payable
    

    loop While Rejected
        Applicant ->> Accounts Payable: Upload expenses
        alt Rejected
            Accounts Payable ->> Applicant: Expenses Rejected
        else Accepted
            Accounts Payable ->> Applicant: Expenses accepted
            Note over Accounts Payable, Applicant: Post-Trip Flow Finished.
        end
    end
```

#### N2 Authorizer Application

N2 Authorizers can also create travel application requests. This is not their
main intended role, but they do have the ability to do so if desired.

##### Pre-Trip Flow

The following diagram simply illustrates the flow between the different actors
involved in the approval of a travel request application by an N2 Authorizer:

```mermaid
sequenceDiagram
    autonumber
    actor N2 Authorizer
    actor N1 Authorizer
    actor Accounts Payable
    actor Travel Agent

    alt Draft Application
        N2 Authorizer ->> N2 Authorizer: Saves Draft Application
    else Finished Application
        N2 Authorizer ->> N1 Authorizer: Submits Finished Application
        alt Rejected
            N1 Authorizer ->> N2 Authorizer: Rejects Second Review
            Note over N1 Authorizer, N2 Authorizer: Pre-Trip Flow Finished.
        else Approved
            N1 Authorizer ->> Accounts Payable: Approves Second Review
            alt Requires No Hotel or Flight
                Accounts Payable ->> N2 Authorizer: Attends Request
            else Requires Hotel or Flight
                Accounts Payable ->> Travel Agent: Attends Request
                Travel Agent ->> N2 Authorizer: Attends Request
                Note over N2 Authorizer, Travel Agent: Pre-Trip Flow Finished.
            end
        end
    end
```

##### Post-Trip Flow

The following diagram simply illustrates the flow between the different actors
involved in the expenses validation of a travel request application by an
N2 Authorizer:

```mermaid
sequenceDiagram
    autonumber
    actor N2 Authorizer
    actor Accounts Payable
    

    loop While Rejected
        N2 Authorizer ->> Accounts Payable: Upload expenses
        alt Rejected
            Accounts Payable ->> N2 Authorizer: Expenses Rejected
        else Accepted
            Accounts Payable ->> N2 Authorizer: Expenses accepted
            Note over N2 Authorizer, Accounts Payable: Post-Trip Flow Finished.
        end
    end
```

#### N1 Authorizer Application

N1 Authorizers are meant to be the most important role when it comes to
athorizing a travel request application, hence they will require no review
process for authorizing the travel request applications they create. But
they are still subject to the review of their travel expense validations by
an Accounts Payable role.

##### Pre-Trip Flow

The following diagram simply illustrates the flow between the different actors
involved in the approval of a travel request application by an N1 Authorizer:

```mermaid
sequenceDiagram
    autonumber
    actor N1 Authorizer
    actor Accounts Payable
    actor Travel Agent

    alt Draft Application
        N1 Authorizer ->> N1 Authorizer: Saves Draft Application
    else Finished Application
        N1 Authorizer ->> Accounts Payable: Submits Finished Application
        alt Requires No Hotel or Flight
            Accounts Payable ->> N1 Authorizer: Attends Request
        else Requires Hotel or Flight
            Accounts Payable ->> Travel Agent: Attends Request
            Travel Agent ->> N1 Authorizer: Attends Request
            Note over N1 Authorizer, Travel Agent: Pre-Trip Flow Finished.
        end
    end
```

##### Post-Trip Flow

The following diagram simply illustrates the flow between the different actors
involved in the expenses validation of a travel request application by an
N1 Authorizer:

```mermaid
sequenceDiagram
    autonumber
    actor N1 Authorizer
    actor Accounts Payable
    

    loop While Rejected
        N1 Authorizer ->> Accounts Payable: Upload expenses
        alt Rejected
            Accounts Payable ->> N1 Authorizer: Expenses Rejected
        else Accepted
            Accounts Payable ->> N1 Authorizer: Expenses accepted
            Note over N1 Authorizer, Accounts Payable: Post-Trip Flow Finished.
        end
    end
```

### Process State Diagram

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