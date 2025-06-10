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