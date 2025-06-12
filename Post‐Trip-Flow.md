# Post-Trip Flow

## Applicant Application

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

## N2 Authorizer Application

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

## N1 Authorizer Application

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
