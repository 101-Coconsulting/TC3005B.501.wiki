# Pre-Trip Flow

**Cancellation.** Another thing that is shared between all different application
authors, is that the cancellation policy is identical. And basically can be
summed up as: _Any travel request application can be cancelled while it's still
part of the Pre-Trip Flow_.

#### Applicant Application

This is the most common use-case for the project. Where a person with the role
of applicant can generate a travel request application. This is basically all
they can do. Generate their travel request applications, and validate their
expenses once their trip has begun.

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

#### N2 Authorizer Application

N2 Authorizers can also create travel application requests. This is not their
main intended role, but they do have the ability to do so if desired.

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

#### N1 Authorizer Application

N1 Authorizers are meant to be the most important role when it comes to
athorizing a travel request application, hence they will require no review
process for authorizing the travel request applications they create. But
they are still subject to the review of their travel expense validations by
an Accounts Payable role.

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