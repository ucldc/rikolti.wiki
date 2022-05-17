# Mappers

Mappers are responsible for converting object metadata from the source metadata model to the UCLDC metadata model. Mappers take as input the vernacular metadata output from the [fetcher](https://github.com/ucldc/rikolti/wiki/Migrating-a-Fetcher) and produce a json record (that conforms to the UCLDC Metadata Model) for each object. We would like mapping to happen as quickly as possible to allow for an iterative process in building new mappers, so we've chosen AWS Glue (built atop Apache Spark) to 

## Glue & Spark

- ChoiceType, resolving ChoiceType
- Schemas vs. Models
- Data Catalog
- Jobs
- Run by Collection

# Writing a Mapper

1. Find the mapper in the existing mapper code base: https://github.com/calisphere-legacy-harvester/dpla-ingestion/tree/ucldc/lib/mappers
2. Analyze the mapper to establish everything it does. 
    1. In the `theoretical` branch, merge the parent mapper down into the child mapper until the target mapper is inheriting from `object`
    2. Refactor the target mapper to be more declarative. Rather than `map_title`, `map_alternative_title`, `map_description`, etc (many of these methods have identical implementations), factor out these identical implementations into methods like `direct_mapping(source_property_name, destination_property_name)` or `array_mapping(array_of_source_properties, dest_prop)`, etc. 
3. Start writing the Spark mapper - with the analysis and refactoring work, many field mappings are simple `select <source_prop> as <dest prop>` and there are only a handful of complex mappings that are more challenging. 

# Deploying the Mapper

# Testing the Mapper