Welcome to the gbhackoff-postcards wiki!

## MP data

Accept: application/json
https://data.parliament.uk/membersdataplatform/services/mnis/members/query/house=Commons|IsEligible=true


- "@Member_Id" (Member_Id)
- "DisplayAs"
- "ListAs"
- "FullTitle"
- "Party":
  - "@Id" (Party_Id)
  - "#text" (Party_Name)
- "MemberFrom" (Constituency)

## Postcodes

https://postcodes.io/

Basic postcode recognition regex (tbc!):

```
^[A-Za-z]{1,2}[0-9][A-Za-z0-9]? ?[0-9][A-Za-z]{2}$
```