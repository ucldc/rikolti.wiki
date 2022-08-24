# Mappers

Mappers are responsible for converting object metadata from the source metadata model to the UCLDC metadata model. Conceptually, mappers take as input the vernacular metadata output from the [fetcher](https://github.com/ucldc/rikolti/wiki/Migrating-a-Fetcher) and produce a JSON record (that conforms to the UCLDC Metadata Model) for each object. 

Mapper Values:
- Clear conceptual mapping
- Transparent error communication
- Can be re-run quickly

# Writing a Mapper

1. Find the preliminary parsing and mapping functions identified from the Migrating a Fetcher process. Migrate to mapper. 

2. Each mapper has its own ID selector function except for `ucd_json`, `ucsf_solr`, `preservica_api` and `usc_oai_dc` - collection using these mappers use 1 of 2 different ID selector functions. Figure out what the ID selector function is for this mapper by searching the collection registry for the mapper type, and looking at the preceding enrichment chain item(s). 

```python
# first two enrichment chain list items for ucd_json and ucsf_solr mapper types:
# note how there is no ID selector function
['/dpla_mapper?mapper_type=ucsf_solr', '/strip_html']
['/dpla_mapper?mapper_type=ucd_json', '/strip_html'] 

# first two enrichment chain list items for preservica_api and usc_oai_dc mapper types:
# note how there's multiple different ID selector functions (create two mapper types?)
['/select-id?prop=id', '/dpla_mapper?mapper_type=preservica_api']
['/select-preservica-id', '/dpla_mapper?mapper_type=preservica_api']

['/select-id?prop=id', '/dpla_mapper?mapper_type=usc_oai_dc']
['/select-id?prop=identifier', '/dpla_mapper?mapper_type=usc_oai_dc']

# first three enrichment chain list items for ucb_bampfa_solr and ucsd_blacklight_dc mapper types:
# if we roll selector up into the mapper, we need to roll jsonfy-prop up into the mapper too.
['/select-id?prop=id', '/jsonfy-prop', '/dpla_mapper?mapper_type=ucb_bampfa_solr'], 
['/select-id?prop=id', '/jsonfy-prop', '/dpla_mapper?mapper_type=ucsd_blacklight_dc'],
```

Migrate to the mapper

3. Find the existing mapper in the `dpla-ingestion` code base: https://github.com/calisphere-legacy-harvester/dpla-ingestion/tree/ucldc/lib/mappers
4. Analyze the mapper to establish everything it does. 
    5. In the `theoretical` branch, merge the parent mapper down into the child mapper until the target mapper is inheriting from `object`
    6. Refactor the target mapper to be more declarative. Rather than `map_title`, `map_alternative_title`, `map_description`, etc (many of these methods have identical implementations), factor out these identical implementations into methods like `direct_mapping(source_property_name, destination_property_name)` or `array_mapping(array_of_source_properties, dest_prop)`, etc. 
7. Start writing the Rikolti mapper - with the analysis and refactoring work, many field mappings are simple `{<dest_prop>: source_metadata.get('<source_prop>')}` and there are only a handful of complex mappings that are more challenging. 

# Deploying the Mapper

# Testing the Mapper