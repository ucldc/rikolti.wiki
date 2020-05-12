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

# Analyzing by the first, second, and third enrichment chain items

## First Enrichment Chain Item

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

## Mappers

If I scrape the first enrichment chain item for all collections except the 10 listed above, the second enrichment chain item is largely the mapper item: `/dpla_mapper?mapper_type=<mapper name>`. There are 197 exceptions where /jsonfy-prop is the second mapper item. /jsonfy-prop always precedes `/dpla_mapper?mapper_type=ucsd_blacklight_dc` 
(for 196 collections) and `/dpla_mapper?mapper_type=ucb_bampfa_solr` (for 1 collection). If I scrape /jsonfy-prop for these 197 collections, I now have enrichment chains for all collections that start with the `/dpla_mapper?mapper_type=<mapper name>`

## Post-Mapper Enrichment Chains

Once I scrape the mappers, analyzing the remaining enrichment chains shows there to be 82 unique enrichment chains. 

--------------------------------------------

# Splitting mappers by 1st enrichment chain item

## `/select-cmis-atom-id`

2 unique ECs over 34 collections; 1 parameter

   1. /required-values-from-collection-registry?field=type&mode=(fill (31x)| overwrite (2x)),

```
/select-cmis-atom-id,
/dpla_mapper?mapper_type=cmis_atom,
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
/required-values-from-collection-registry?field=type&mode=(fill (31x)| overwrite (2x)),
/required-values-from-collection-registry?field=title&mode=fill,
/set-ucldc-dataprovider,
/dedupe-sourceresource,
/validate_mapv3
```


## `/select-id?prop=uid` aka: Nuxeo enrichment chains (222 collections)

There are 4 variations of the Nuxeo enrichment chain and all account for the enrichment chain that starts with `/select-id?prop=uid`. 2 of them are different only in whitespace representation: an `\r\n` at every line break vs. just an `\n` at every line break, so let us call them the same.  

All three remaining enrichment chains are similar but for two parameters: 

   1. enrich type bool?
   2. type fill vs. type overwrite

```	
/select-id?prop=uid,
/dpla_mapper?mapper_type=ucldc_nuxeo,
/enrich_earliest_date,
/enrich_date,
    /enrich-type, (1x)
/filter_fields?keys=sourceResource,
/required-values-from-collection-registry?field=rights&mode=fill,
/required-values-from-collection-registry?field=type&mode=(fill (2x)|overwrite (1x)),
/required-values-from-collection-registry?field=title&mode=fill,
/set-ucldc-dataprovider,
/dedupe-sourceresource,
/validate_mapv3
```

## `(/)?select-oac-id`

14 unique ECs all begin with this selector across 4 different mappers: oac_dc (10 ECs), oac_dc_suppress_publisher (2 ECs), oac_dc_suppress_desc_2 (1 EC), sjsu_islandora (1 EC). 1 EC with mapper oac_dc is an obvious outlier.

The remaining 13 ECs are all similar but for 6 parameters:

   1. forward / prefixing "select-oac-id"
   2. mapper type 
   3. copy publisher bool?
   4. regex bool?
   5. rights fill vs. rights overwrite 
   6. type fill vs. type overwrite

```
(/)?select-oac-id,		(2x without, 11x with)
/dpla_mapper?mapper_type=(oac_dc_suppress_publisher (2x)|oac_dc_suppress_desc_2 (1x)|oac_dc (9x)|sjsu_islandora (1x)),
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
    /copy_prop?prop=sourceResource%2Fpublisher&to_prop=dataProvider, (11x - the two suppress publisher mappers are missing this, duh)
/enrich_language,
/lookup?prop=sourceResource%2Flanguage%2Fname&target=sourceResource%2Flanguage%2Fname&substitution=iso639_3,
/lookup?prop=sourceResource%2Flanguage%2Fname&target=sourceResource%2Flanguage%2Fiso639_3&substitution=iso639_3&inverse=True,
/copy_prop?prop=provider%2Fname&to_prop=dataProvider&skip_if_exists=True,
/set_prop?prop=sourceResource%2FstateLocatedIn&value=California,
/enrich_location?prop=sourceResource%2FstateLocatedIn,
    /replace_regex?prop=sourceResource%2Fpublisher&regex=%5C%24%5CS&new=--, (1x)
/filter_fields?keys=sourceResource,
/required-values-from-collection-registry?field=rights&mode=(fill (12x)|overwrite (1x)),
/required-values-from-collection-registry?field=type&mode=(fill (10x)|overwrite (3x)),
/required-values-from-collection-registry?field=title&mode=fill,
/set-ucldc-dataprovider,
/dedupe-sourceresource,
/validate_mapv3
```

The weird outlier: 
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
/validate_mapv3',
```

## `/select-id?prop=id` 

Since this first ec item appears in 91 unique enrichment chains across 1,163 collections, it made some sense to split these out by mapper. This is the list of mappers and their counts across the 91 unique enrichment chains:

| Mapper Type | Num Unique ECs | Num Collections |
| --- | --- | --- |
| `mapper_type=contentdm_oai_dc`| 18| 284 |
| `mapper_type=cavpp_islandora`| 3| 200 |
| `mapper_type=ucsd_blacklight_dc`| 2|195|
| `mapper_type=usc_oai_dc`| 5| 75 |
| `mapper_type=calpoly_oai_dc`| 2| 53 |
| `mapper_type=chapman_oai_dc`| 2| 48 |
| `mapper_type=chs_islandora`| 1|43|
| `mapper_type=flickr_sppl`| 2|33|
| `mapper_type=csa_omeka`| 1|29|
| `mapper_type=up_oai_dc`| 6| 27|
| `mapper_type=sjsu_islandora`| 6| 25|
| `mapper_type=youtube_video_snippet`| 4| 18|
| `mapper_type=quartex_oai`| 2|18|
| `mapper_type=omeka`| 6| 12 |
| `mapper_type=csudh_contentdm_oai_dc`| 2|11|
| `mapper_type=burbank_islandora`| 1|11|
| `mapper_type=lapl_oai`| 2|10|
| `mapper_type=islandora_oai_dc`| 2| 9|
| `mapper_type=pspl_oai_dc`| 1|8|
| `mapper_type=black_gold_oai`| 1|8|
| `mapper_type=chico_oai_dc`| 1|7|
| `mapper_type=flickr_sdasm`| 1|5|
| `mapper_type=flickr_api`| 2|4|
| `mapper_type=cca_vault_oai_dc`| 1|4|
| `mapper_type=omeka_nothumb`| 2|3|
| `mapper_type=ucb_tind_marc`| 1|3|
| `mapper_type=uci_didl`| 1|3|
| `mapper_type=csu_sac_oai_dc`| 2| 2|
| `mapper_type=yosemite_oai_dc`| 2|2|
| `mapper_type=caltech_restrict`| 1|2|
| `mapper_type=ucsc_oai_dpla`| 1 |2|
| `mapper_type=lapl_26096`| 1|1|
| `mapper_type=califa_oai_dc`| 1|1|
| `mapper_type=contentdm_oai_dc_get_sound_thumbs`| 1|1|
| `mapper_type=ucb_bampfa_solr`| 1|1|
| `mapper_type=csuci_mets`| 1|1|
| `mapper_type=csu_dspace_mets`| 1|1|
| `mapper_type=tv_academy_oai_dc`| 1|1|
| `mapper_type=ucb_tind_oai`| 1|1|

### '/select-id?prop=id,/dpla_mapper?mapper_type=contentdm_oai_dc,`

18 unique enrichments
23 EC items in common 
3 common EC items have 2 different parameters
5 different locations within the EC chain in which unique items are added

SHRED = 
```
/shred\?prop=sourceResource%2Fsubject%2Fname,
/shred\?prop=sourceResource%2Fcreator,
/shred\?prop=sourceResource%2Ftype,
/filter_fields\?keys=sourceResource,
```

```
/select-id?prop=id,
/dpla_mapper?mapper_type=contentdm_oai_dc,
    (2 ECs add /drop-long-values?field=description&max_length=150 here)
    (5 different ECs add /strip_html alone with 1 of the same ECs that added /drop-long-values)
/cleanup_value,
/move_date_values?prop=sourceResource%2Fsubject,
/move_date_values?prop=sourceResource%2Fspatial,
    (only 17 ECs have /shred?prop=sourceResource%2Fspatial&delim=--)
    (2 of which are followed by either 
        /shred?prop=sourceResource%2Fdescription&delim=%3Cbr%3E, OR 
        /drop-long-values?field=description&max_length=150,)
/enrich-subject,
/enrich_earliest_date,
/enrich_date,
/enrich-type,
/enrich-format,
/enrich_location,
/copy_prop?prop=originalRecord%2Fcollection&to_prop=dataProvider,
/enrich_language,
/lookup?prop=sourceResource%2Flanguage%2Fname&target=sourceResource%2Flanguage%2Fname&substitution=iso639_3,
/lookup? prop=sourceResource%2Flanguage%2Fname&target=sourceResource%2Flanguage%2Fiso639_3&substitution=iso639_3&inverse=True,
/copy_prop?prop=provider%2Fname&to_prop=dataProvider(&no_overwrite=True (15x) | &skip_if_exists=True (2x)),
/set_prop\?prop=sourceResource%2FstateLocatedIn&value=California,
/enrich_location\?prop=sourceResource%2FstateLocatedIn,
    17 ECs add SHRED here while 1 EC adds /filter_fields?keys=sourceResource,
/required-values-from-collection-registry\?field=rights&mode=(fill (16x) | overwrite (2x))
/required-values-from-collection-registry?field=type&mode=(fill (14x) | overwrite (4x))
    9 ECs add: /required-values-from-collection-registry\?field=title&mode=fill,
/set-ucldc-dataprovider, (18x)
    3 ECs add: /drop-long-values?field=description&max_length=250,
/dedupe-sourceresource, (18x)
/validate_mapv3 (18x)
```

### `/select-id?prop=id,/dpla_mapper?mapper_type=cavpp_islandora,`

3 unique enrichments serving 200 collections. One variant is just a trailing comma, removing that comma and evaluating the 2 unique chains reveals 1 chain with 1 parameter:

1. /required-values-from-collection-registry?field=type&mode=(fill (183x) | overwrite (17x)),

```
/select-id?prop=id,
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
/required-values-from-collection-registry?field=type&mode=(fill (183x) | overwrite (17x)),
/required-values-from-collection-registry?field=title&mode=fill,
/set-ucldc-dataprovider,
/dedupe-sourceresource,
/validate_mapv3
```

### `/select-id?prop=id,(.*)/dpla_mapper?mapper_type=ucsd_blacklight_dc,`

2 unique enrichments with 1 parameter between the two; ucsd_blacklight_dc *always* has jsonfy-prop between select-id and the mapper:

```
/select-id?prop=id,
/jsonfy-prop,
/dpla_mapper?mapper_type=ucsd_blacklight_dc,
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
/copy_prop?prop=sourceResource%4Fpublisher&to_prop=dataProvider,
/enrich_language,
/lookup?prop=sourceResource%2Flanguage%2Fname&target=sourceResource%2Flanguage%2Fname&substitution=iso639_3,
/lookup?prop=sourceResource%2Flanguage%2Fname&target=sourceResource%2Flanguage%2Fiso639_3&substitution=iso639_3&inverse=True,
/copy_prop?prop=provider%2Fname&to_prop=dataProvider&skip_if_exists=True,
/set_prop?prop=sourceResource%2FstateLocatedIn&value=California,
/enrich_location?prop=sourceResource%2FstateLocatedIn,
/filter_fields?keys=sourceResource,
/required-values-from-collection-registry?field=rights&mode=fill,
/required-values-from-collection-registry?field=type&mode=(fill (110x)|overwrite (85x)),
/required-values-from-collection-registry?field=title&mode=fill,
/set-ucldc-dataprovider,
/dedupe-sourceresource,
/validate_mapv3
```

### `/select-id?prop=id,/dpla_mapper?mapper_type=usc_oai_dc,`

5 enrichment chains over 75 collections; 1 significant outlier, setting that one aside
2 parameters

    1. /required-values-from-collection-registry?field=type&mode=(fill (73x)|overwrite (1x)),
    2. /validate_map (1x) | /validate_mapv3 (73x)

```
/select-id?prop=id,
/dpla_mapper?mapper_type=usc_oai_dc,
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
/copy_prop?prop=provider%2Fname&to_prop=dataProvider&no_overwrite=True,
/set_prop?prop=sourceResource%2FstateLocatedIn&value=California,
/enrich_location?prop=sourceResource%2FstateLocatedIn,
/shred?prop=sourceResource%2Fsubject%2Fname,
/shred?prop=sourceResource%2Fcreator,
/shred?prop=sourceResource%2Ftype,
/filter_fields?keys=sourceResource,
/required-values-from-collection-registry?field=rights&mode=fill,
/required-values-from-collection-registry?field=type&mode=(fill (73x)|overwrite (1x)),
/required-values-from-collection-registry?field=title&mode=fill,
/set-ucldc-dataprovider,
/dedupe-sourceresource,
   /validate_map (1x) | /validate_mapv3 (73x)
```

The one outlier: 

```
/select-id?prop=id,
/dpla_mapper?mapper_type=usc_oai_dc,
/cleanup_value,
/move_date_values?prop=sourceResource%2Fsubject,
/move_date_values?prop=sourceResource%2Fspatial,
/shred?prop=sourceResource%2Fspatial&delim=--,
/enrich_earliest_date,
/enrich_date,
unescape-xhtml-entities?field=sourceResource,
/enrich-subject,
/enrich-type,
/enrich-format,
/enrich_location,
/copy_prop?prop=originalRecord%2Fcollection&to_prop=dataProvider,
/enrich_language,
/copy_prop?prop=provider%2Fname&to_prop=dataProvider&no_overwrite=True,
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

### `/select-id?prop=id,/dpla_mapper?mapper_type=calpoly_oai_dc,`

2 unique enrichment chains across 53 collections. Variation because one collection has /enrich-format before /enrich-type, though the rest of the EC is identical:

```
/select-id?prop=id,
/dpla_mapper?mapper_type=calpoly_oai_dc,
/strip_html,
/cleanup_value,
/move_date_values?prop=sourceResource%2Fsubject,
/move_date_values?prop=sourceResource%2Fspatial,
/shred?prop=sourceResource%2Fspatial&delim=--,
/enrich-subject,
/enrich_earliest_date,
/enrich_date,
    /enrich-type,/enrich-format, (52x)
    /enrich-format,/enrich-type, (1x)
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
/validate_mapv3"
```

### `/select-id?prop=id,/dpla_mapper?mapper_type=chapman_oai_dc,`

2 unique chains across 48 collections, with only one difference:

    1. /required-values-from-collection-registry?field=type&mode=(overwrite (40x)|fill (8x)),

```
/select-id?prop=id,
/dpla_mapper?mapper_type=chapman_oai_dc,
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
/filter_fields?keys=sourceResource,
/required-values-from-collection-registry?field=rights&mode=fill,
/required-values-from-collection-registry?field=type&mode=(overwrite (40x)|fill (8x)),
/set-ucldc-dataprovider,
/dedupe-sourceresource,
/validate_mapv3
```

### `/select-id?prop=id,/dpla_mapper?mapper_type=chs_islandora,`

1 unique enrichment chain over 43 collections

```
/select-id?prop=id,
/dpla_mapper?mapper_type=chs_islandora,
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

### `/select-id?prop=id,/dpla_mapper?mapper_type=flickr_sppl,`

2 unique ECs over 33 collections variants on type=fill (30)|overwrite(3)

```
/select-id?prop=id,
/dpla_mapper?mapper_type=flickr_sppl,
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
/required-values-from-collection-registry?field=type&mode=(fill (30x)|overwrite (3x)),
/required-values-from-collection-registry?field=title&mode=fill,
/set-ucldc-dataprovider,
/dedupe-sourceresource,
/validate_mapv3
```

### `/select-id?prop=id,/dpla_mapper?mapper_type=omeka,`

6 unique enrichments
27 EC items in common 
1 common EC item has 2 different parameters
2 different locations within the EC chain in which unique items are added

```
/select-id?prop=id,
/dpla_mapper?mapper_type=omeka,
    /strip_html,/cleanup_value, (3x)
    /cleanup_value (1x)
    /cleanup_value,/strip_html,/drop-long-values?field=description&max_length=150, (1x)
    /strip_html,/drop-long-values?field=description&max_length=150,/cleanup_value, (1x)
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
/copy_prop?prop=provider%2Fname&to_prop=dataProvider,
    /copy_prop?prop=sourceResource%2Fdescription&to_prop=sourceResource%2Ftitle,(1x)
/set_prop?prop=sourceResource%2FstateLocatedIn&value=California,
/enrich_location?prop=sourceResource%2FstateLocatedIn,
/shred?prop=sourceResource%2Fsubject%2Fname,
/shred?prop=sourceResource%2Fcreator,
/shred?prop=sourceResource%2Ftype,
/filter_fields?keys=sourceResource,
/required-values-from-collection-registry?field=rights&mode=fill,
/required-values-from-collection-registry?field=type&mode=(overwrite (1x) | fill (5x))
/required-values-from-collection-registry?field=title&mode=fill,
/set-ucldc-dataprovider,
/dedupe-sourceresource,
/validate_mapv3
```

### `/select-id?prop=id,/dpla_mapper?mapper_type=sjsu_islandora,`

6 unique enrichments
28 EC items in common 
2 common EC item has 2 different parameters
5 different locations within the EC chain in which unique items are added

```
/select-id?prop=id,
/dpla_mapper?mapper_type=sjsu_islandora,
    /strip_html, (2x)
/cleanup_value,
/move_date_values?prop=sourceResource%2Fsubject,
/move_date_values?prop=sourceResource%2Fspatial,
/shred?prop=sourceResource%2Fspatial&delim=--,
/enrich-subject,
/enrich_earliest_date,
/enrich_date,
/enrich-type,
/enrich-format,
    /enrich_location, (5x)
/copy_prop?prop=originalRecord%2Fcollection&to_prop=dataProvider,
/enrich_language,
/lookup?prop=sourceResource%2Flanguage%2Fname&target=sourceResource%2Flanguage%2Fname&substitution=iso639_3,
/lookup?prop=sourceResource%2Flanguage%2Fname&target=sourceResource%2Flanguage%2Fiso639_3&substitution=iso639_3&inverse=True,
/copy_prop?prop=provider%2Fname&to_prop=dataProvider&(skip_if_exists=true (2x) |no_overwrite=True (4x)),
    /copy_prop\?prop=sourceResource%2Fspatial&to_prop=sourceResource%2Ftemporal&skip_if_exists=true,
/set_prop\?prop=sourceResource%2FstateLocatedIn&value=California,
/enrich_location?prop=sourceResource%2FstateLocatedIn,
/shred?prop=sourceResource%2Fsubject%2Fname,
/shred?prop=sourceResource%2Fcreator,
/shred?prop=sourceResource%2Ftype,
/filter_fields?keys=sourceResource,
/required-values-from-collection-registry?field=rights&mode=fill,
/required-values-from-collection-registry?field=type&mode=(fill (4x) |overwrite (2x)),
/required-values-from-collection-registry\?field=title&mode=fill,
/set-ucldc-dataprovider,
    /drop-long-values?field=description&max_length=250, (2x)
/dedupe-sourceresource,
/validate_mapv3,
    /unset_prop?prop=sourceResource%2Fspatial(1x)
```

### /select-id?prop=id,/dpla_mapper?mapper_type=up_oai_dc,

6 unique enrichments
28 EC items in common 
1 common EC item has 2 different parameters
2 different locations within the EC chain in which unique items are added

```
/select-id?prop=id,
/dpla_mapper?mapper_type=up_oai_dc,
    /strip_html, (4x) OR /strip_html,/drop-long-values?field=description&max_length=150, (1x)
/cleanup_value,
/move_date_values?prop=sourceResource%2Fsubject,
/move_date_values?prop=sourceResource%2Fspatial,
/shred?prop=sourceResource%2Fspatial&delim=--,
    /drop-long-values?field=description&max_length=150, (2x)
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
/required-values-from-collection-registry?field=type&mode=(fill (4x) | overwrite (2x))
/required-values-from-collection-registry?field=title&mode=fill,
/set-ucldc-dataprovider,
/dedupe-sourceresource,
/validate_mapv3
