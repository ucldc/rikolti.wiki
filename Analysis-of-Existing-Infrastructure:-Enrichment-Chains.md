# Unique Enrichment Chains 

As of Feb. 13th, 2020, there are 27,341 total collections in the registry, of which only 2,699 collections have enrichment chains. Across those 2,699 collections, there are 139 unique enrichment chains. 

The most common enrichment chain is used 651 times (~24% of collections with enrichment chains). 
About 74% of collections with enrichment chains have one of the top 10 most common enrichment chains. 

64 collections have their own unique enrichment chain.

The number of collections implementing the 10 most common enrichment chains: 
`651, 436, 174, 148, 136, 131, 110, 80, 63, 60`

## The 5 most common enrichment chains:

651 collections implement this chain:
```
/select-oac-id,
/dpla_mapper?mapper_type=oac_dc,
/strip_html,
/set_context,
/cleanup_value,
/move_date_values?prop=sourceResource%2Fsubject,
/move_date_values?prop=sourceResource%2Fspatial,
/shred?prop=sourceResource%2Fspatial&delim=--,
/capitalize_value?exclude=sourceResource%2Frelation,
/enrich-subject,
/enrich_earliest_date,
/enrich_date,
/enrich-type,
/enrich-format,
/enrich_location,
/geocode,
/copy_prop?prop=sourceResource%2Fpublisher&to_prop=dataProvider,
/enrich_language,
/lookup?prop=sourceResource%2Flanguage%2Fname&target=sourceResource%2Flanguage%2Fname&substitution=iso639_3,
/lookup?prop=sourceResource%2Flanguage%2Fname&target=sourceResource%2Flanguage%2Fiso639_3&substitution=iso639_3&inverse=True,
/copy_prop?prop=provider%2Fname&to_prop=dataProvider&skip_if_exists=True,
/set_prop?prop=sourceResource%2FstateLocatedIn&value=California,
/enrich_location?prop=sourceResource%2FstateLocatedIn,
/validate_mapv3
```
--------------------------------------------
436 collections implement this chain: 
```
/select-oac-id,
/dpla_mapper?mapper_type=oac_dc,
/strip_html,
/set_context,
/cleanup_value,
/move_date_values?prop=sourceResource%2Fsubject,
/move_date_values?prop=sourceResource%2Fspatial,
/shred?prop=sourceResource%2Fspatial&delim=--,
/capitalize_value?exclude=sourceResource%2Frelation,
/enrich-subject,
/enrich_earliest_date,
/enrich_date,
/enrich_date?prop=sourceResource%2Fdate,
/enrich-type,
/enrich-format,
/enrich_location,
/copy_prop?prop=sourceResource%2Fpublisher&to_prop=dataProvider,
/enrich_language,
/lookup?prop=sourceResource%2Flanguage%2Fname&target=sourceResource%2Flanguage%2Fname&substitution=iso639_3,
/lookup?prop=sourceResource%2Flanguage%2Fname&target=sourceResource%2Flanguage%2Fiso639_3&substitution=iso639_3&inverse=True,
/copy_prop?prop=provider%2Fname&to_prop=dataProvider&skip_if_exists=True,
/set_prop?prop=sourceResource%2FstateLocatedIn&value=California,
/enrich_location?prop=sourceResource%2FstateLocatedIn,
/filter_fields?keys=sourceResource,
/required-values-from-collection-registry?field=rights&mode=fill,
/required-values-from-collection-registry?field=type&mode=fill,
/required-values-from-collection-registry?field=title&mode=fill,
/set-ucldc-dataprovider,
/dedupe-sourceresource,
/validate_mapv3
```
--------------------------------------------
174 collections implement this chain:
```
/dpla_mapper?mapper_type=cavpp_islandora,
/replace_substring?prop=sourceResource&old=Unknown&new=,
/strip_html,
/cleanup_value,
/move_date_values?prop=sourceResource%2Fsubject,
/move_date_values?prop=sourceResource%2Fspatial,
/shred?prop=sourceResource%2Fspatial&delim=--,
/enrich-subject,
/enrich_earliest_date,
/enrich_date,
/enrich-type,
/enrich-format,
/enrich_location,
/copy_prop?prop=originalRecord%2Fcollection&to_prop=dataProvider,
/enrich_language,
/lookup?prop=sourceResource%2Flanguage%2Fname&target=sourceResource%2Flanguage%2Fname&substitution=iso639_3,
/lookup?prop=sourceResource%2Flanguage%2Fname&target=sourceResource%2Flanguage%2Fiso639_3&substitution=iso639_3&inverse=True,
/copy_prop?prop=provider%2Fname&to_prop=dataProvider&skip_if_exists=true,
/set_prop?prop=sourceResource%2FstateLocatedIn&value=California,
/enrich_location?prop=sourceResource%2FstateLocatedIn,
/shred?prop=sourceResource%2Fsubject%2Fname,
/shred?prop=sourceResource%2Fcreator,
/shred?prop=sourceResource%2Ftype,
/filter_fields?keys=sourceResource,
/required-values-from-collection-registry?field=rights&mode=fill,
/required-values-from-collection-registry?field=type&mode=fill,
/required-values-from-collection-registry?field=title&mode=fill,
/set-ucldc-dataprovider,
/dedupe-sourceresource,
/validate_mapv3
```
--------------------------------------------
148 collections implement this chain:
```
/dpla_mapper?mapper_type=ucldc_nuxeo,
/enrich_earliest_date,
/enrich_date,
/filter_fields?keys=sourceResource,
/required-values-from-collection-registry?field=rights&mode=fill,
/required-values-from-collection-registry?field=type&mode=fill,
/required-values-from-collection-registry?field=title&mode=fill,
/set-ucldc-dataprovider,
/dedupe-sourceresource,
/validate_mapv3
```
--------------------------------------------
136 collections implement this chain:
```
/dpla_mapper?mapper_type=contentdm_oai_dc,
/cleanup_value,
/move_date_values?prop=sourceResource%2Fsubject,
/move_date_values?prop=sourceResource%2Fspatial,
/shred?prop=sourceResource%2Fspatial&delim=--,
/enrich-subject,
/enrich_earliest_date,
/enrich_date,
/enrich-type,
/enrich-format,
/enrich_location,
/copy_prop?prop=originalRecord%2Fcollection&to_prop=dataProvider,
/enrich_language,
/lookup?prop=sourceResource%2Flanguage%2Fname&target=sourceResource%2Flanguage%2Fname&substitution=iso639_3,
/lookup?prop=sourceResource%2Flanguage%2Fname&target=sourceResource%2Flanguage%2Fiso639_3&substitution=iso639_3&inverse=True,
/copy_prop?prop=provider%2Fname&to_prop=dataProvider&no_overwrite=True,
/set_prop?prop=sourceResource%2FstateLocatedIn&value=California,
/enrich_location?prop=sourceResource%2FstateLocatedIn,
/shred?prop=sourceResource%2Fsubject%2Fname,
/shred?prop=sourceResource%2Fcreator,
/shred?prop=sourceResource%2Ftype,
/filter_fields?keys=sourceResource,
/required-values-from-collection-registry?field=rights&mode=fill,
/required-values-from-collection-registry?field=type&mode=fill,
/set-ucldc-dataprovider,
/dedupe-sourceresource,
/validate_mapv3
```
--------------------------------------------
## Code used: 
```shell
python manage.py shell
```
```python
from library_collection.models import Collection
rich_collection = Collection.objects.exclude(enrichments_item__exact='')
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

	print(len(matched))
	print(len(remainder))
	unique_enrichments.append({'enrichment_string': enrichment, 'collections': matched, 'count': len(matched)})
	rich_collection = remainder
```