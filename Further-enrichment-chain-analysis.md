# Unique Enrichment Chains 

As of May. 6th, 2020, there are 27,422 total collections in the registry, of which only 2,063 collections have enrichment chains *and* have a harvest type that is not equal to None. Across those 2,063 collections, there are 132 unique enrichment chains. 

--------------------------------------------
## Code used: 
```shell
python manage.py shell
```
```python
from library_collection.models import Collection
rich_collection = Collection.objects.exclude(enrichments_item__exact='').exclude(harvest_type__exact='X')
print(len(rich_collections))
unique_enrichments = []

while len(rich_collection) > 0:
	remainder = []
	matched = []
	enrichment = rich_collection[0].enrichments_item
	print(enrichment)
	for collection in rich_collection:
	    if collection.enrichments_item == enrichment:
	        matched.append(collection)
	    else:
	        remainder.append(collection)

	unique_enrichments.append({'enrichment_string': enrichment, 'collections': matched, 'count': len(matched)})
	rich_collection = remainder

print(len(unique_enrichments))
```

# First Enrichment Chain Item

Testing table rendering

| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

| Command | Description |
| --- | --- |
| git status | List all new or modified files |
| git diff | Show file differences that haven't been staged |


| First enrichment chain item | Num unique chains | Num collections |
| --- | --- | --- |
| /sfpl-marc-id, | 1 | 1 |
| /ucsb-aleph-marc-id, | 1 | 1 |
| /csl-marc-id, | 2 | 2 |
| /dpla_mapper?mapper_type=ucsf_solr, | 2 | 2 |
| /select-id?prop=identifier, | 2 | 2 |
| select-oac-id, | 2 | 4 |
| select-id?prop=id, | 3 | 6 |
| /select-id?prop=metadata/identifier, | 5 | 6 |
| /dpla_mapper?mapper_type=ucd_json, | 1 | 8 |
| /select-id?prop=PID, | 4 | 8 |
| /select-cmis-atom-id, | 2 | 34 |
| /select-id?prop=uid, | 4 | 222 |
| /select-oac-id, | 12 | 604 |
| /select-id?prop=id, | 91 | 1163 |

The vast majority of enrichment chains start with getting an identifier in one of 12 different ways. There are 10 collections that skip this step: 2 collections (each with their own unique enrichment chain) skip this step and jump straight into `/dpla_mapper?mapper_type=ucsf_solr`, and 8 collections (all using the same unique enrichment chain) skip this step and jump straight into `/dpla_mapper?mapper_type=ucd_json`. 

# Mappers

If I scrape the first enrichment chain item for all collections except the 10 listed above, the second enrichment chain item is largely the mapper item: `/dpla_mapper?mapper_type=<mapper name>`. There are 197 exceptions where /jsonfy-prop is the second mapper item. /jsonfy-prop always precedes `/dpla_mapper?mapper_type=ucsd_blacklight_dc` 
(for 196 collections) and `/dpla_mapper?mapper_type=ucb_bampfa_solr` (for 1 collection). If I scrape /jsonfy-prop for these 197 collections, I now have enrichment chains for all collections that start with the `/dpla_mapper?mapper_type=<mapper name>`

# Post-Mapper Enrichment Chains

Once I scrape the mappers, analyzing the remaining enrichment chains shows there to be 82 unique enrichment chains. 