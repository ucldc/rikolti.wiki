Things to Test For

# Test that the metadata-fetcher runs (unit tests): 
- metadata-fetcher should save an API response if it gets one
- metadata-fetcher should communicate an error message and move on to the next page (if possible) if it's unable to get an API response
- metadata-fetcher should communicate an error message and quit if it's unable to get an API response and unable to move on to the next page

# Test that the metadata-fetcher is retrieving accurate pages (data fidelity/acceptance tests):
- not sure how we test this, maybe for each fetcher type we select a rather stagnant collection and assert that the content is the same? 
- Create some sample of collections for which we can know what the page looks like

# Test that the metadata-fetcher works within the Rikolti system (integration tests): 
- can be triggered by the Collection Registry
- can be triggered manually

# Test that the metadata-mapper runs (unit tests):
- metadata-mapper should save a set of mapped and enriched records
- metadata-mapper should save a set of just mapped records if the appropriate flag is set
- metadata-mapper should communicate an error message if it's unable to parse, map, or enrich a certain record or page of records

# Test that the metadata-mapper is creating accurate data records (data fidelity/acceptance tests):
- Develop against a relatively small sample of collections
- Test against a larger sample of collections for which we can know what the mapped data looks like
- Finalize against the entire set of collections in Solr (understanding that there will be "natural" data drift due to updates from the source institution)

# Test that the metadata-mapper works within the Rikolti system (integration tests):
- can be triggered by the Collection Registry
- can be triggered manually