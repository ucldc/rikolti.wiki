There are 41 enrichment functions, listed here with the number of times they are used in an enrichment chain:

- [x] '/required-values-from-collection-registry': 6711, 
- [x] '/shred': 5146, 
- [x] '/copy_prop': 4161, 
- [x] '/move_date_values': 4158, 
- [x] '/lookup': 3980, 
- [ ] '/enrich_location': 3865, 
- [ ] '/enrich_date': 3288, 
- [ ] ~~'/dpla_mapper': 2358,~~
- [ ] '/enrich_earliest_date': 2355,
- [ ] '/validate_mapv3': 2343,
- [ ] '/filter_fields': 2333,
- [x] '/set-ucldc-dataprovider': 2333,
- [ ] '/dedupe-sourceresource': 2333,
- [ ] '/enrich-type': 2081,
- [ ] '/enrich-subject': 2080,
- [ ] '/enrich-format': 2080,
- [ ] '/set_prop': 2080,
- [ ] '/enrich_language': 2079,
- [ ] '/cleanup_value': 2076,
- [ ] '/select-id': 1720,
- [x] '/strip_html': 1660,
- [x] '/set_context': 994,
- [ ] '/capitalize_value': 994,
- [ ] '/select-oac-id': 570,
- [ ] '/jsonfy-prop': 293,
- [ ] '/drop-long-values': 51,
- [ ] '/select-cmis-atom-id': 21,
- [ ] '/select-preservica-id': 18,
- [ ] '/replace_regex': 17,
- [ ] '/replace_substring': 16,
- [ ] '/validate_mapv3\r\n': 13,
- [ ] '/unset_prop': 11,
- [ ] 'select-id': 6,
- [ ] 'select-oac-id': 4,
- [ ] '/geocode': 2,
- [ ] '/csl-marc-id': 2,
- [ ] '/ucsb-aleph-marc-id': 1,
- [ ] '/sfpl-marc-id': 1,
- [ ] 'unescape-xhtml-entities': 1,
- [ ] '/validate_map': 1,
- [ ] '/validate_mapv3,': 1

```python
from collections import Counter
from library_collection.models import Collection
rich_collections = Collection.published.all()
enrichments = [rc.enrichment_array for rc in rich_collections]
all_enrichments = sum(enrichments, [])
stripped_enrichments = [e.split('?')[0] for e in all_enrichments]
count_stripped_enrichments = Counter(stripped_enrichments)
count_stripped_enrichments
count_all_enrichments = Counter(all_enrichments)
count_all_enrichments

def group_collections(collection_list, group_by, dict_name='matched'):
    group_list = []
    while len(collection_list) > 0:
        remainder = []
        matched = []
        match_value = group_by(collection_list[0])
        for collection in collection_list:
            if group_by(collection) == match_value:
                matched.append(collection)
            else:
                remainder.append(collection)
        group_list.append({
            dict_name: match_value,
            'collections': matched,
            'count': len(matched)
        })
        collection_list = remainder
    return group_list

group_enrichments = group_collections(all_enrichments, lambda e: e.split('?')[0])
sub_group_enrichments = [{
    'enrichment_function': e['matched'], 
    'parameters': Counter(e['collections']), 
    'count': e['count']
} for e in group_enrichments]
sub_group_enrichments.sort(key=lambda e: e['count'], reverse=True)
table_view = ""
for e in sub_group_enrichments:
    list_view = "<ul>"
    for p, p_count in e['parameters'].items():
        list_view = f"{list_view}<li>{p}: {p_count}</li>"
    list_view = f"{list_view}</ul>"
    table_view = f"{table_view}| {e['enrichment_function']} | {e['count']} | {list_view} |\n"

print(
    "| Enrichment Function | Usage Count | Parameterized Usage Count |\n"
    "| --- | --- | --- |\n"
    f"{table_view}"
)
```

| Enrichment Function | Usage Count | Parameterized Usage Count |
| --- | --- | --- |
| /required-values-from-collection-registry | 6713 | <ul><li>/required-values-from-collection-registry?field=rights&mode=fill: 2310</li><li>/required-values-from-collection-registry?field=type&mode=fill: 1961</li><li>/required-values-from-collection-registry?field=title&mode=fill: 2035</li><li>/required-values-from-collection-registry?field=type&mode=overwrite: 373</li><li>/required-values-from-collection-registry?field=rights&mode=overwrite: 34</li></ul> |
| /shred | 5146 | <ul><li>/shred?prop=sourceResource%2Fspatial&delim=--: 2078</li><li>/shred?prop=sourceResource%2Fsubject%2Fname: 1021</li><li>/shred?prop=sourceResource%2Fcreator: 1021</li><li>/shred?prop=sourceResource%2Ftype: 1021</li><li>/shred?prop=sourceResource%2Fdescription&delim=%3Cbr%3E: 5</li></ul> |
| /copy_prop | 4161 | <ul><li>/copy_prop?prop=sourceResource%2Fpublisher&to_prop=dataProvider: 675</li><li>/copy_prop?prop=provider%2Fname&to_prop=dataProvider&skip_if_exists=True: 1000</li><li>/copy_prop?prop=originalRecord%2Fcollection&to_prop=dataProvider: 1105</li><li>/copy_prop?prop=provider%2Fname&to_prop=dataProvider&skip_if_exists=true: 440</li><li>/copy_prop?prop=sourceResource%4Fpublisher&to_prop=dataProvider: 293</li><li>/copy_prop?prop=provider%2Fname&to_prop=dataProvider: 86</li><li>/copy_prop?prop=provider%2Fname&to_prop=dataProvider&no_overwrite=True: 549</li><li>/copy_prop?prop=sourceResource%2Fspatial&to_prop=sourceResource%2Ftemporal&skip_if_exists=true: 1</li><li>/copy_prop?prop=sourceResource%2Fdescription&to_prop=sourceResource%2Ftitle: 1</li><li>/copy_prop?prop=originalRecord%2Ftype&to_prop=sourceResource%2Fformat: 11</li></ul> |
| /move_date_values | 4158 | <ul><li>/move_date_values?prop=sourceResource%2Fsubject: 2079</li><li>/move_date_values?prop=sourceResource%2Fspatial: 2079</li></ul> |
| /lookup | 3980 | <ul><li>/lookup?prop=sourceResource%2Flanguage%2Fname&target=sourceResource%2Flanguage%2Fname&substitution=iso639_3: 2031</li><li>/lookup?prop=sourceResource%2Flanguage%2Fname&target=sourceResource%2Flanguage%2Fiso639_3&substitution=iso639_3&inverse=True: 1946</li><li>/lookup?prop=sourceResource%2Fformat&target=sourceResource%2Fformat&substitution=scdl_fix_format: 3</li></ul> |
| /enrich_location | 3865 | <ul><li>/enrich_location: 1785</li><li>/enrich_location?prop=sourceResource%2FstateLocatedIn: 2080</li></ul> |
| /enrich_date | 3288 | <ul><li>/enrich_date: 2335</li><li>/enrich_date?prop=sourceResource%2Fdate: 953</li></ul> |
| /enrich_earliest_date | 2355 | <ul><li>/enrich_earliest_date: 2355</li></ul> |
| /validate_mapv3 | 2343 | <ul><li>/validate_mapv3: 2343</li></ul> |
| /filter_fields | 2333 | <ul><li>/filter_fields?keys=sourceResource: 2333</li></ul> |
| /set-ucldc-dataprovider | 2333 | <ul><li>/set-ucldc-dataprovider: 2333</li></ul> |
| /dedupe-sourceresource | 2333 | <ul><li>/dedupe-sourceresource: 2333</li></ul> |
| /enrich-type | 2081 | <ul><li>/enrich-type: 2081</li></ul> |
| /enrich-subject | 2080 | <ul><li>/enrich-subject: 2080</li></ul> |
| /enrich-format | 2080 | <ul><li>/enrich-format: 2080</li></ul> |
| /set_prop | 2080 | <ul><li>/set_prop?prop=sourceResource%2FstateLocatedIn&value=California: 2080</li></ul> |
| /enrich_language | 2079 | <ul><li>/enrich_language: 2079</li></ul> |
| /cleanup_value | 2076 | <ul><li>/cleanup_value: 2076</li></ul> |
| /select-id | 1720 | <ul><li>/select-id?prop=uid: 278</li><li>/select-id?prop=id: 1429</li><li>/select-id?prop=PID: 3</li><li>/select-id?prop=metadata/identifier: 7</li><li>/select-id?prop=identifier: 3</li></ul> |
| /strip_html | 1660 | <ul><li>/strip_html: 1660</li></ul> |
| /set_context | 994 | <ul><li>/set_context: 994</li></ul> |
| /capitalize_value | 994 | <ul><li>/capitalize_value?exclude=sourceResource%2Frelation: 994</li></ul> |
| /select-oac-id | 570 | <ul><li>/select-oac-id: 570</li></ul> |
| /jsonfy-prop | 293 | <ul><li>/jsonfy-prop: 293</li></ul> |
| /drop-long-values | 51 | <ul><li>/drop-long-values?field=description&max_length=150: 42</li><li>/drop-long-values?field=description&max_length=250: 8</li><li>/drop-long-values?field=description&max_length=1000: 1</li></ul> |
| /select-cmis-atom-id | 21 | <ul><li>/select-cmis-atom-id: 21</li></ul> |
| /select-preservica-id | 18 | <ul><li>/select-preservica-id: 18</li></ul> |
| /replace_regex | 17 | <ul><li>/replace_regex?prop=sourceResource%2Fpublisher&regex=%5C%24%5CS&new=--: 10</li><li>/replace_regex?prop=sourceResource%2Fsubject&regex=%5C%24%5CS&new=--: 3</li><li>/replace_regex?prop=sourceResource%2Fcontributor&regex=%5C%24%5CS&new=--: 3</li><li>/replace_regex?prop=sourceResource%2Fcreator&regex=%5C%24%5CS&new=--: 1</li></ul> |
| /replace_substring | 16 | <ul><li>/replace_substring?prop=sourceResource%2Fsubject&old=%5Blcsh%5D&new=: 2</li><li>/replace_substring?prop=sourceResource%2Fsubject&old=%5Blcna%5D&new=: 1</li><li>/replace_substring?prop=sourceResource%2Fsubject&old=%5Baacr2%5D&new=: 1</li><li>/replace_substring?prop=sourceResource%2Ftitle&old=%5Bgraphic%5D&new=: 3</li><li>/replace_substring?prop=sourceResource%2Ftitle&old=%5Bgraphic&new=: 3</li><li>/replace_substring?prop=sourceResource%2Ftitle&old=graphic%5D&new=: 3</li><li>/replace_substring?prop=sourceResource%2Ftitle&old=%5Bgraphic%5B&new=: 3</li></ul> |
| /validate_mapv3 | 13 | <ul><li>/validate_mapv3: 13</li></ul> |
| /unset_prop | 11 | <ul><li>/unset_prop?prop=sourceResource%2Fspatial,: 1</li><li>/unset_prop?prop=sourceResource%2Fprovenance: 10</li></ul> |
| select-id | 6 | <ul><li>select-id?prop=id: 6</li></ul> |
| select-oac-id | 4 | <ul><li>select-oac-id: 4</li></ul> |
| /geocode | 2 | <ul><li>/geocode: 2</li></ul> |
| /csl-marc-id | 2 | <ul><li>/csl-marc-id: 2</li></ul> |
| /ucsb-aleph-marc-id | 1 | <ul><li>/ucsb-aleph-marc-id: 1</li></ul> |
| /sfpl-marc-id | 1 | <ul><li>/sfpl-marc-id: 1</li></ul> |
| unescape-xhtml-entities | 1 | <ul><li>unescape-xhtml-entities?field=sourceResource: 1</li></ul> |
| /validate_map | 1 | <ul><li>/validate_map: 1</li></ul> |
| /validate_mapv3, | 1 | <ul><li>/validate_mapv3,: 1</li></ul> |





Removed DPLA Mapper from above table:
| Enrichment Function | Usage Count | Parameterized Usage Count |
| --- | --- | --- |
| /dpla_mapper | 2358 | <ul><li>/dpla_mapper?mapper_type=oac_dc: 571</li><li>/dpla_mapper?mapper_type=ucd_json: 13</li><li>/dpla_mapper?mapper_type=ucldc_nuxeo: 278</li><li>/dpla_mapper?mapper_type=ucsb_aleph_marc: 1</li><li>/dpla_mapper?mapper_type=ucb_tind_marc: 23</li><li>/dpla_mapper?mapper_type=ucsc_oai_dpla: 10</li><li>/dpla_mapper?mapper_type=ucsd_blacklight_dc: 292</li><li>/dpla_mapper?mapper_type=csa_omeka: 44</li><li>/dpla_mapper?mapper_type=ucla_solr_dc: 3</li><li>/dpla_mapper?mapper_type=oac_dc_suppress_publisher: 2</li><li>/dpla_mapper?mapper_type=quartex_oai: 46</li><li>/dpla_mapper?mapper_type=sjsu_islandora: 24</li><li>/dpla_mapper?mapper_type=cca_vault_oai_dc: 4</li><li>/dpla_mapper?mapper_type=chs_islandora: 36</li><li>/dpla_mapper?mapper_type=contentdm_oai_dc: 311</li><li>/dpla_mapper?mapper_type=cmis_atom: 21</li><li>/dpla_mapper?mapper_type=black_gold_oai: 9</li><li>/dpla_mapper?mapper_type=calpoly_oai_dc: 77</li><li>/dpla_mapper?mapper_type=csu_sac_oai_dc: 2</li><li>/dpla_mapper?mapper_type=csudh_contentdm_oai_dc: 10</li><li>/dpla_mapper?mapper_type=oac_dc_suppress_desc_2: 1</li><li>/dpla_mapper?mapper_type=chula_vista_pl_contentdm_oai_dc: 5</li><li>/dpla_mapper?mapper_type=lapl_oai: 10</li><li>/dpla_mapper?mapper_type=sfpl_marc: 1</li><li>/dpla_mapper?mapper_type=lapl_26096: 1</li><li>/dpla_mapper?mapper_type=ucsf_solr: 2</li><li>/dpla_mapper?mapper_type=cavpp_islandora: 245</li><li>/dpla_mapper?mapper_type=up_oai_dc: 19</li><li>/dpla_mapper?mapper_type=chapman_oai_dc: 48</li><li>/dpla_mapper?mapper_type=preservica_api: 19</li><li>/dpla_mapper?mapper_type=csl_marc: 1</li><li>/dpla_mapper?mapper_type=contentdm_oai_dc_get_sound_thumbs: 1</li><li>/dpla_mapper?mapper_type=pspl_oai_dc: 8</li><li>/dpla_mapper?mapper_type=omeka: 28</li><li>/dpla_mapper?mapper_type=chico_oai_dc: 7</li><li>/dpla_mapper?mapper_type=ucb_bampfa_solr: 1</li><li>/dpla_mapper?mapper_type=islandora_oai_dc: 9</li><li>/dpla_mapper?mapper_type=youtube_video_snippet: 17</li><li>/dpla_mapper?mapper_type=csuci_mets: 1</li><li>/dpla_mapper?mapper_type=pastperfect_xml: 5</li><li>/dpla_mapper?mapper_type=caltech_restrict: 2</li><li>/dpla_mapper?mapper_type=usc_oai_dc: 75</li><li>/dpla_mapper?mapper_type=yosemite_oai_dc: 4</li><li>/dpla_mapper?mapper_type=emuseum_xml: 1</li><li>/dpla_mapper?mapper_type=csu_dspace_mets: 1</li><li>/dpla_mapper?mapper_type=flickr_api: 1</li><li>/dpla_mapper?mapper_type=sierramadre_marc: 1</li><li>/dpla_mapper?mapper_type=burbank_islandora: 11</li><li>/dpla_mapper?mapper_type=omeka_nothumb: 3</li><li>/dpla_mapper?mapper_type=sanjose_pastperfect: 1</li><li>/dpla_mapper?mapper_type=tv_academy_oai_dc: 1</li><li>/dpla_mapper?mapper_type=flickr_sdasm: 5</li><li>/dpla_mapper?mapper_type=flickr_sppl: 33</li><li>/dpla_mapper?mapper_type=internet_archive: 2</li><li>/dpla_mapper?mapper_type=arck_oai: 11</li></ul> |