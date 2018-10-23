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
jq '[.Members.Member[] | {member_id: .["@Member_Id"], member_name: .DisplayAs, full_title: .FullTitle, party_id: .Party["@Id"], party_name: .Party["#text"], constituency_name: .MemberFrom}]' < mp-data.json > mp-data-out.json
```

- "@Member_Id" (Member_Id)
- "DisplayAs"
- "ListAs"
- "FullTitle"
- "Party":
  - "@Id" (Party_Id)
  - "#text" (Party_Name)
- "MemberFrom" (Constituency)

## Constituencies

Accept: application/json
http://data.parliament.uk/membersdataplatform/services/mnis/ReferenceData/Constituencies/

```
jq '[.Constituencies.Constituency[] | select(.ONSCode != null) | {consituency_id: .Constituency_Id, constituency_name: .Name, constituency_onscode: .ONSCode}]' < constituency-data.json > constituency-data-out.json
```

## Combined MP/Constituency data

```
jq -s '[ .[0] + .[1] | group_by(.constituency_name)[] | select(length > 1) | add ]' mp-data-out.json constituency-data-out.json > full-mp-data.json
```

## Postcodes

https://postcodes.io/

Basic postcode recognition regex (tbc!):

```
^[A-Za-z]{1,2}[0-9][A-Za-z0-9]? ?[0-9][A-Za-z]{2}$
```

## MP images

http://data.parliament.uk/membersdataplatform/imageservices.aspx