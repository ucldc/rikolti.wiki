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

## `/select-id?prop=uid` aka: Nuxeo enrichment chains (222 collections)

There are 4 variations of the Nuxeo enrichment chain and all account for the enrichment chain that starts with `/select-id?prop=uid`

2 of them are different only in whitespace representation: an `\r\n` at every line break vs. just an `\n` at every line break. The remaining 3 unique enrichment chains are quite similar. Looking at one of the chains: 

```	
/select-id?prop=uid
/dpla_mapper?mapper_type=ucldc_nuxeo
/enrich_earliest_date
/enrich_date
/enrich-type
/filter_fields?keys=sourceResource
/required-values-from-collection-registry?field=rights&mode=fill
/required-values-from-collection-registry?field=type&mode=fill
/required-values-from-collection-registry?field=title&mode=fill
/set-ucldc-dataprovider
/dedupe-sourceresource
/validate_mapv3'
```

The second chain deviates in that it removes `/enrich-type`. The third chain deviates in that it removes `/enrich-type` and sets `mode=overwrite` in this item: `/required-values-from-collection-registry?field=type&mode=overwrite` instead of `mode=fill`

## `(/)?select-oac-id`

14 unique ECs all begin with this selector across 4 different mappers: 
oac_dc (10 ECs)
oac_dc_suppress_publisher, (2 ECs)
oac_dc_suppress_desc_2, (1 EC)
sjsu_islandora (1 EC)

### `select-oac-id,/dpla_mapper?mapper_type=oac_dc`

9 ECs are all similar with one outlier:
30 EC items in common 
2 common EC items have 2 different parameters
1 different location within the EC chain in which unique items are added
```
'(/)?select-oac-id, (2 without preceding /), (7 with it)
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
    /replace_regex?prop=sourceResource%2Fpublisher&regex=%5C%24%5CS&new=--, (1x)
/filter_fields?keys=sourceResource,
/required-values-from-collection-registry?field=rights&mode=(fill (8x) |overwrite (1x)),
/required-values-from-collection-registry?field=type&mode=(fill (7x) | overwrite (2x)),
/required-values-from-collection-registry?field=title&mode=fill,
/set-ucldc-dataprovider,
/dedupe-sourceresource,
/validate_mapv3
```

The one outlier is similar up to enrich location, but then skips all the registry required values, the set-ucldc-dataprovider item, and the dedupe sourceresource item:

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

### `select-oac-id,/dpla_mapper?mapper_type=oac_dsc_suppress_publisher (2x)|sjsu_islandora (1x)|oac_dc_suppress_dsc_2 (1x)`

4 ECs are all similar with one outlier:
?? EC items in common 
? common EC items have 2 different parameters
? different location within the EC chain in which unique items are added

```
/select-oac-id,
/dpla_mapper?mapper_type=oac_dc_suppress_publisher (2x) | sjsu_islandora (1x) | oac_dc_suppress_desc_2 (1x)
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
    /copy_prop?prop=sourceResource%2Fpublisher&to_prop=dataProvider (for oac_suppress_desc_2 & sjsu_islandora)
/enrich_language,
/lookup?prop=sourceResource%2Flanguage%2Fname&target=sourceResource%2Flanguage%2Fname&substitution=iso639_3,
/lookup?prop=sourceResource%2Flanguage%2Fname&target=sourceResource%2Flanguage%2Fiso639_3&substitution=iso639_3&inverse=True,
/copy_prop?prop=provider%2Fname&to_prop=dataProvider&skip_if_exists=True,
/set_prop?prop=sourceResource%2FstateLocatedIn&value=California,
/enrich_location?prop=sourceResource%2FstateLocatedIn,
/filter_fields?keys=sourceResource,
/required-values-from-collection-registry?field=rights&mode=fill,
/required-values-from-collection-registry?field=type&mode=(fill (3x)|overwrite (1x)),
/required-values-from-collection-registry?field=title&mode=fill,
/set-ucldc-dataprovider,
/dedupe-sourceresource,
/validate_mapv3
```

## `/select-id?prop=id` 

Since this first ec item appears in 91 unique enrichment chains across 1,163 collections, it made some sense to split these out by mapper. This is the list of mappers and their counts across the 91 unique enrichment chains:

| Mapper Type | Num Unique ECs |
| --- | --- |
| `mapper_type=contentdm_oai_dc`| 18|
| `mapper_type=omeka`| 6|
| `mapper_type=sjsu_islandora`| 6|
| `mapper_type=up_oai_dc`| 6|
| `mapper_type=usc_oai_dc`| 5|
| `mapper_type=youtube_video_snippet`| 4|
| `mapper_type=cavpp_islandora`| 3|
| `mapper_type=calpoly_oai_dc`| 2|
| `mapper_type=chapman_oai_dc`| 2|
| `mapper_type=csu_sac_oai_dc`| 2|
| `mapper_type=csudh_contentdm_oai_dc`| 2|
| `mapper_type=flickr_api`| 2|
| `mapper_type=flickr_sppl`| 2|
| `mapper_type=islandora_oai_dc`| 2|
| `mapper_type=lapl_oai`| 2|
| `mapper_type=omeka_nothumb`| 2|
| `mapper_type=quartex_oai`| 2|
| `mapper_type=ucsd_blacklight_dc`| 2|
| `mapper_type=yosemite_oai_dc`| 2|
| `mapper_type=black_gold_oai`| 1|
| `mapper_type=burbank_islandora`| 1|
| `mapper_type=califa_oai_dc`| 1|
| `mapper_type=caltech_restrict`| 1|
| `mapper_type=cca_vault_oai_dc`| 1|
| `mapper_type=chico_oai_dc`| 1|
| `mapper_type=chs_islandora`| 1|
| `mapper_type=contentdm_oai_dc_get_sound_thumbs`| 1|
| `mapper_type=csa_omeka`| 1|
| `mapper_type=csu_dspace_mets`| 1|
| `mapper_type=csuci_mets`| 1|
| `mapper_type=flickr_sdasm`| 1|
| `mapper_type=internet_archive`| 1|
| `mapper_type=lapl_26096`| 1|
| `mapper_type=pspl_oai_dc`| 1|
| `mapper_type=tv_academy_oai_dc`| 1|
| `mapper_type=ucb_bampfa_solr`| 1|
| `mapper_type=ucb_tind_marc`| 1|
| `mapper_type=ucb_tind_oai`| 1|
| `mapper_type=uci_didl`| 1|
| `mapper_type=ucsc_oai_dpla`| 1 |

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

One combined chain = 
```
/select-id?prop=id, (18x)
/dpla_mapper?mapper_type=contentdm_oai_dc, (18x)
/drop-long-values?field=description&max_length=150, (2x)
/strip_html, (5x)
/cleanup_value, (18x)
/move_date_values?prop=sourceResource%2Fsubject, (18x)
/move_date_values?prop=sourceResource%2Fspatial, (18x)
/shred?prop=sourceResource%2Fspatial&delim=--', (17x)
/shred?prop=sourceResource%2Fdescription&delim=%3Cbr%3E', (1x)
/drop-long-values?field=description&max_length=150', (1x)
/enrich-subject, (18x)
/enrich_earliest_date, (18x)
/enrich_date, (18x)
/enrich-type, (18x)
/enrich-format, (18x)
/enrich_location, (18x)
/copy_prop?prop=originalRecord%2Fcollection&to_prop=dataProvider, (18x)
/enrich_language, (18x)
/lookup?prop=sourceResource%2Flanguage%2Fname&target=sourceResource%2Flanguage%2Fname&substitution=iso639_3, (18x)
/lookup? prop=sourceResource%2Flanguage%2Fname&target=sourceResource%2Flanguage%2Fiso639_3&substitution=iso639_3&inverse=True, (18x)
/copy_prop?prop=provider%2Fname&to_prop=dataProvider(&no_overwrite=True (15x) | &skip_if_exists=True (2x)), (18x)
/set_prop\?prop=sourceResource%2FstateLocatedIn&value=California, (18x)
/enrich_location\?prop=sourceResource%2FstateLocatedIn, (18x)
SHRED (17x) | /filter_fields?keys=sourceResource, (1x)
/required-values-from-collection-registry\?field=rights&mode=(fill (16x) | overwrite (2x))
/required-values-from-collection-registry?field=type&mode=(fill (14x) | overwrite (4x))
/required-values-from-collection-registry\?field=title&mode=fill, (9x)
/set-ucldc-dataprovider, (18x)
/drop-long-values?field=description&max_length=250, (3x)
/dedupe-sourceresource, (18x)
/validate_mapv3 (18x)
```

Only the common pieces: 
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

### '/select-id?prop=id,/dpla_mapper?mapper_type=omeka,`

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
