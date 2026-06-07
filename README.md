[Cms Nursing Home Compare API](https://apify.com/jeeves_is_my_copilot/cms-nursing-home-compare-api?fpr=data)

Searches CMS nursing home data and returns normalized facility/rating records.

## Best for

- Care facility research
- Market and regional healthcare analysis
- Facility shortlist enrichment

## Input

- `queries` (array, required): city, ZIP, facility name, or related terms
- `state` (string, optional): 2-letter state filter
- `maxItemsPerQuery` (integer): max records per query
- `includeRaw` (boolean): include raw payload

## Output

Typical fields:

- `source`, `query`, `recordType`
- `title`, `identifier`, `url`, `summary`
- `state`, `city`, `address`, `phone`
- `overallRating`, `healthInspectionRating`, `staffingRating`, `qualityMeasureRating`
- `raw` (optional)

## Example input

```
{
  "queries": ["Phoenix"],
  "state": "AZ",
  "maxItemsPerQuery": 20,
  "includeRaw": false
}
```

## Example output

```
{
  "source": "cms",
  "query": "Phoenix",
  "recordType": "nursing_home",
  "title": "THE TERRACES OF PHOENIX",
  "identifier": "035003",
  "url": "https://www.medicare.gov/care-compare/results?...",
  "summary": "Address: 7550 NORTH 16TH STREET | Overall Rating: 5",
  "state": "AZ",
  "city": "PHOENIX",
  "address": "7550 NORTH 16TH STREET",
  "phone": "6029444455",
  "overallRating": "5",
  "healthInspectionRating": "3",
  "staffingRating": "5",
  "qualityMeasureRating": "5"
}
```

## Notes

- Rating availability can vary by facility and data refresh timing.