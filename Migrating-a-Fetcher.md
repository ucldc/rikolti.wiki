- Figure out what sort of ID generator collections using this fetcher use. 
- Look up the old fetcher in the existing harvester codebase. 
- Isolate out any fetcher-level mapping that may exist in the old fetcher - track it for later. 
- Determine how pagination works for that source type. 
- Fetcher is a stateless iterator inspired by python generators (in so far as the API it's hitting is stateless - some APIs use resumption tokens, for example) - determine a basic lambda payload that exists in a stateless way. 

# ID Generation

Let's say we're migrating Fetcher Y. First we'll find all the collections that use Fetcher Y by going to registry.cdlib.org and limiting on "Harvest Type" (another name for Fetcher Type; ie: https://registry.cdlib.org/?harvest_type=NUX). The mapping of Harvest Type to Fetcher Type is listed here: https://github.com/ucldc/harvester/blob/master/harvester/fetcher/controller.py#L38. We then want to see how the Calisphere ID is created for all the collections we just selected. The Calisphere ID is created as, typically, the first item in the existing enrichment chain list. 

It is best to do this programmatically by getting onto the registry machine and starting the django shell with `python manage.py shell` and then the following:

```
from library_collection.models import Collection
from collections import Counter

nuxeo_collections = Collection.objects.exclude(enrichments_item__exact='').filter(harvest_type='NUX')
enrichment_chains = [nc.enrichments_item for nc in nuxeo_collections]
enrichment_chains = [ec.split('\n') for ec in enrichment_chains]
id_creation = [ec[0] for ec in enrichment_chains]
unique_id_creators = Counter(id_creation)
print(unique_id_creators)
```

Ideally, there is only one unique id creator for a given fetcher type, but there may be multiple different ones. If there is not, we will need to make a decision about this. 


