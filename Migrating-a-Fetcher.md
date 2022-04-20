# Fetcher, Generically

The fetcher is a stateless iterator inspired by python generators. (PyCon 2013 talk by Ned Batchelder on generators: https://www.youtube.com/watch?v=EnSu9hHGq5o) All the fetcher must do is hit an institution's API, parse the results as json, stash them in s3, and increment to get the next page of results. Because of this very simple job, we've chosen to deploy the fetcher as an AWS Lambda function for a serverless solution with very low start-up cost (as compared to creating a Fargate container). 

## AWS Lambda
AWS Lambda functions require an entry point that takes a payload and a context. The entry point to our AWS Lambda function is [lambda_handler(payload, context)](https://github.com/ucldc/rikolti/blob/main/metadata-fetcher/lambda_function.py#L36). This entry point takes a json payload that generically looks like:

```json
{
    "collection_id": 466,
    "harvest_type": "NuxeoFetcher",
    "write_page": 0,
    "harvest_data": {}
}
```

In this case, `466` is the collection ID as defined by the [Collection Registry](https://registry.cdlib.org/). `"NuxeoFetcher"` is the name of the `Fetcher` subclass that should be used to handle this fetch task. `0` is the next page number to write to in s3, as in `0.jsonl`. Finally, `harvest_data` is a dictionary of information used by the `Fetcher` subclass `NuxeoFetcher` to produce the request to the institutional API. We'll take a look at examples of `harvest_data` later. 

Each AWS Lambda function should typically retrieve only 1 page of metadata records, ie - making only 1 request to the institutional API. This is because AWS Lambda functions time out at 15 minutes, but we don't know when we start the job how many pages of records we'll be retrieving or how long it will take to retrieve them. 
> Note: There may be some exceptions to the 1 request per lambda rule on fetcher initialization. Relevant results of these exceptional requests should be cached in the harvest data dictionary for subsequent calls to the AWS Lambda function. 

In this case, `lambda_handler` takes this payload, and creates a `NuxeoFetcher` object, passing it the entire payload on initialization. The `NuxeoFetcher` object does the work of fetching a page, stashing the page in s3, and incrementing itself in its `fetch_page()` method. If there is more to fetch, `lambda_handler` will kick off a new lambda function with the fetcher's internal state as payload to the next lambda function. 

> Note: While AWS Lambda functions do time out at 15 minutes, under the hood AWS Lambda keeps instances warm - so we do not see a significant overhead in performance by starting a new lambda function for each page. 

## Fetcher Class

The `Fetcher` abstract class defines `fetch_page(self)`, which generally enforces a workflow of building a request, issuing the request using `requests.get()`, getting the records, stashing them on s3, and incrementing. To this end, the Fetcher abstract class generically handles the stashing of files on s3 and any errors raised by `requests.get()`, but merely defines the following method signatures: `build_fetch_request(self)`, `get_records(self, http_resp)`, and `increment(self, http_resp)`. These methods are left to be implemented by Fetcher subclasses. Finally, `json(self)` should return the fetcher's internal state to be passed as a payload to the next lambda function (or should return None if there are no more pages to fetch). 

> Note: The `Fetcher` is designed to use a `DEBUG` flag to run locally and stash metadata on the local filesystem. If `DEBUG` is False, the metadata fetcher will stash metadata on s3 and will run in AWS. The Fetcher abstract class also generically handles this difference with `fetch_to_local` and `fetch_to_s3`. 

#### `build_fetch_request(self)`
Builds a dictionary of parameters for the call to that institution's API using `requests.get()`. This method should minimally return `{'url': <str>}` but may also include `{'headers': {}, 'params': {}}` or any other options accepted by [requests.get()](https://docs.python-requests.org/en/latest/api/#requests.get). This method takes no arguments - the fetcher's own internal state as set by `__init__` should know enough to produce this fetch request's parameters. 

#### `get_records(self, http_resp)`
Parses an `http_resp` from the institution's API into a list of records. This method should return a list of dictionaries which can easily be serialized by `json.dumps` into json line format. Takes as an argument a [requests.Response](https://docs.python-requests.org/en/latest/api/#requests.Response) object.

#### `increment(self, http_resp)`
Increments the internal state for fetching the next page. This method has no return value, but instead updates class member variables. Takes as an argument the [requests.Response](https://docs.python-requests.org/en/latest/api/#requests.Response) object from the institutional API call, which often includes either a resumptionToken or page information relevant for producing the next request. This is comparable to the `__next__()` python function. 

It is assumed the `__init__(self)` method will have to be subclassed as well, in order to initialize the fetcher with data specific to a particular fetcher type that is stored in the `payload['harvest_data']` dictionary. 

# Writing a Fetcher Subclass

- Figure out what sort of ID generator collections using this fetcher use. 
- Look up the old fetcher in the existing harvester codebase. 
- Isolate out any fetcher-level mapping that may exist in the old fetcher - track it for later. 
- Determine how pagination works for that source type. 
- Fetcher is a stateless iterator inspired by python generators (in so far as the API it's hitting is stateless - some APIs use resumption tokens, for example) - determine a basic lambda payload that exists in a stateless way. 

## ID Generation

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


