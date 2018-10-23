Welcome to the gbhackoff-postcards wiki!

## MP data

Accept: application/json
https://data.parliament.uk/membersdataplatform/services/mnis/members/query/house=Commons|IsEligible=true

```
curl -L -X GET \
  'https://data.parliament.uk/membersdataplatform/services/mnis/members/query/house=Commons|IsEligible=true' \
  -H 'Accept: application/json' \
  -H 'cache-control: no-cache'
```

```
jq '[.[] | {message: .commit.message, name: .commit.committer.name}]'
```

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

## MP images

http://data.parliament.uk/membersdataplatform/imageservices.aspx