This documentation assumes a functional knowledge of Python and boto3. This documentation also assumes a basic understanding of the AWS Lambda service. 

To follow step-by-step guides, this documentation assumes you have ssh access to the Collection Registry, access to the registry role account, and familiarity with running the Django shell. 

# Requirements

Mappers are responsible for converting object metadata from the source metadata model to the UCLDC metadata model. Mappers take as input a page of records described in a given institution's vernacular from the [fetcher](https://github.com/ucldc/rikolti/wiki/Migrating-a-Fetcher), parse individual records out of this response, map these records to the UCLDC metadata model, and write a JSON-line file storing these mapped records. 

## Limitations

While it does generally make sense to have one mapper per collection, that would result in thousands of mappers. Instead, when harvesting data from the same source (for example - Content DM), we'll re-use an existing mapper (for example, the OAI Content DM mapper). Sometimes, tweaks do need to be made to an existing mapper for new data. We do not guarantee that these tweaks do not affect a re-harvest of existing data, but do try to minimize the impact a given tweak would have. If significant changes are needed, then we will create a new mapper (typically a subclass of the closest existing mapper). 

Mappers 

# Mapper Principles:

## Clear conceptual mapping
We would love to make a domain specific language (DSL) at some point with a front-end interface for librarians to tweak their own mappings. In the meantime, the more clarity we can offer on a "data stack trace", the better we are able to understand why a particular piece of data ended up where, and the more quickly we are able to offer adjustments to the data mapping for contributors.

## Transparent error communication
When a mapping goes awry, whether due to data errors or an error with the mapping component, we should have a clear understanding of what went wrong. If there is a data error, the error message should point us at the problematic vernacular API response stashed in s3, tell us which record in that file was a problem, and what field caused the issue (both the source field and the target field). Furthermore, the mapper component should greedily map as many records as possible despite any issues - a data problem in one record should not cause the entire collection to wait. 

## Can be re-run quickly
We understand mapping a collection to be an iterative process and ongoing dialogue with the source institution. The mapper run time should not get in the way of productive dialogue. 

## Systems Architecture & Software Architecture Mutability
We understand this architecture to be drafted based off programmatic analysis of the existing Mapper classes and experience gathered from working with the existing system. No one person has experience touching every mapper in this system, so this architecture may not fully encompass all cases of what the existing mappers do, and may need to be reconfigured. We do believe our existing architecture accounts for most of what the existing mappers do, but I've listed a few 'growth areas' below that might get explored as we build out the mappers:

## Systems Architecture
In the systems infrastructure architecture, we currently use a pure AWS Lambda implementation. We may move towards a queue (like Amazon Simple Queuing Service) + Lambda, or even a queue + AWS Fargate. I believe this shift will be relatively straightforward. 

## Software Architecture
In designing the software architecture, I have tried to define objects in such a way to make it obvious where a particular piece of logic should live. I've tried to name classes and methods such that they read as sentences, and try my best to write semantically meaningful statements with those classes and methods. 

# Mapper Infrastructure

Our mappers run on AWS Lambda. This serverless solution allows us to run mappers on demand with no provisioning or maintenance overhead. Our AWS Lambda is currently configured to use Amazon Linux 2, Kernel 4.14, x86_64 architecture, Python 3.9, in the US West 2 region.

Unlike the fetchers, mappers can be run in parallel - we don't have to wait on a resumption token from an external API. The `lambda_shepherd` is an AWS Lambda function that gets a list of all pages of vernacular API responses (typically a response containing a set of 100 records or fewer) for a given collection and starts a `lambda_function` for each page. The `lambda_function` maps a single page of records.

AWS Lambda functions require an entry point that takes a payload and a context. The entry point to the `lambda_shepherd` is `lambda_handler(payload, context)`. This entry point takes a JSON payload that generally looks like: 

```
{
    "collection_id": 466,
    "source_type": "nuxeo"
}
```

The entry point to the `lambda_function` is `lambda_handler(payload, context)`. This entry point takes a json payload that generally looks like:

```
{
    "collection_id": 466,
    "source_type": "nuxeo",
    "page_filename": "1"
}
```

# Mapper Software Architecture

A Rikolti mapper is a conceptual grouping of objects that achieve the objective outlined at the start of this document for a particular collection. The base mapper set is composed of three classes: a `VernacularReader` class, a `Record` class, and a `UCLDCWriter` class. 

A given mapper subclass set is typically composed of just two classes: a `Vernacular` class, and a `Record` class. 

The `lambda_function` enforces the following order of operations and takes as input the collection id, the data source type (currently stored in the registry's enrichment chain as `/dpla_ingestion?mapper_type=<source_type>`), and a page filename: 

1. Select an appropriate source `vernacular` based on the `<source_type>`.
2. Get the vernacular API response for the page file stored in the `vernacular_metadata/<collection_id>/<page_filename>` path.
3. Parse records out of the API response.
4. Run each record's `.toUCLDC()` method to map the records to the UCLDC data model.
5. Write the records to a page at `mapped_metadata/<collection_id>/<page_filename>.

## `VernacularReader` and subclasses

The `VernacularReader` defines the methods: `get_local_api_response()`, `get_s3_api_response()`, and `local_path()`. The Vernacular Reader generally knows how to read a vernacular api response - either from the local filesystem (in case DEBUG is set) or from s3. 

`Vernacular` subclasses must, at a minimum, specify a `parse()` method. The `parse()` method should take a vernacular API response and understand how to parse it into individual metadata records. The `parse()` method should return a list of `Records`. 

## `Record` class and subclasses

The `Record` base class stores a single metadata record in `self.source_metadata` member variable and defines helper and utility methods - methods which might at a future date constitute the basis for a DSL. Currently, that set is quite small and limited to just `collate_subfield`, but the intention is for it to grow. 

`Record` subclasses must, at a minimum, specify a `to_UCLDC()` method. The `to_UCLDC()` method should understand how to map the source record to the UCLDC data model. The `to_UCLDC()` method should return a dictionary in the UCLDC data model. 

> TODO: for ease of migration path, should the Record subclass define a `Record.to_harvester1_fetched_state()` where the "mapping" code that currently exists in the harvester gets moved to? Or is this just too confusing? 

## `UCLDCWriter` class

The `UCLDCWriter` defines the methods: `write_local_mapped_metadata()`, `write_s3_mapped_metadata()`, and `local_path()`. The UCLDC Writer generally knows how to write a page of mapped metadata - either to the local filesystem (in the case DEBUG is set) or from s3. 

# Writing a Mapper

1. Identify parsing and mapping functions previously done in the Fetcher.
2. Migrate the parsing work to the `Parser`.
3. Identify the ID selector enrichment chain item. TODO: where does this go exactly?
4. Find the existing mapper in the dpla-ingestion codebase and analyze it.
5. Refactor the existing mapper in the dpla-ingestion codebase. 
6. Migrate the fetcher's mapping work and the mapper's mapping work to the `to_UCLDC()` method. 
7. Run tests, analyze test output against enrichment chains for collections using this mapper. 

Notes:
One issue I see with this process is that we could get the mapper just right for, say, collection 92, but then turn our attention to collection 184 and realize that adjustments are needed to get collection 184 just right. Those adjustments could have impact on the mapper for collection 92, but because the mapping process has already been run for collection 92, we won't notice until we go to re-harvest collection 92. 

On the other hand, in order to enforce a rule that all changes to a mapper are run across all collections using a given mapping, that would involve running mappers over potentially hundreds of collections every single time an update is made, and then running integration testing against existing data to ensure that the positive effects of a mapper change have taken, while no new problems have been produced anywhere else. 

1. Find the preliminary parsing and mapping functions identified from the Migrating a Fetcher process. Identify which of this logic is doing parsing work and which is doing mapping work. 

2. Pull the parsing work into the Vernacular's `.parse()` method.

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

Migrate to the Record's `.toUCLDC()` method. 

3. Find the existing mapper in the `dpla-ingestion` code base: https://github.com/calisphere-legacy-harvester/dpla-ingestion/tree/ucldc/lib/mappers
4. Analyze the mapper to establish everything it does. 
    5. In the `theoretical` branch, merge the parent mapper down into the child mapper until the target mapper is inheriting from `object`
    6. Refactor the target mapper to be more declarative. Rather than `map_title`, `map_alternative_title`, `map_description`, etc (many of these methods have identical implementations), factor out these identical implementations into methods like `direct_mapping(source_property_name, destination_property_name)` or `array_mapping(array_of_source_properties, dest_prop)`, etc. 
7. Start writing the Rikolti mapper - with the analysis and refactoring work, many field mappings are simple `{<dest_prop>: source_metadata.get('<source_prop>')}` and there are only a handful of complex mappings that are more challenging. 

# Deploying the Mapper

# Testing the Mapper