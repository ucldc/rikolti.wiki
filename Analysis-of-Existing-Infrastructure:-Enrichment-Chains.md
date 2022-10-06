# Enrichment Chains 
[Last Updated Oct 5, 2022]

This document assumes you have access to the Collection Registry machine, can use the registry role account, and have run `python manage.py shell` from within the avram codebase. This document also assumes you have run the following python code before running any of the scripts listed below:

```python
from library_collection.models import Collection
def group_collections(collection_list, group_by, display_name='matched'):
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
            display_name: match_value,
            'collections': matched,
            'count': len(matched)
        })
        collection_list = remainder
    return group_list
```

## Collection Count
- Total Collections: 27,797 
- Collections with Enrichment Chains: 3,184 
- Collections Ready for Publication: 2,358
- Collections Ready for Publication with Enrichment Chains: 2,358

```python
from library_collection.models import Collection
num_total_collections = len(Collection.objects.all())
num_collections_with_enrichments = len(Collection.objects.exclude(enrichments_item__exact=''))
num_collections_ready_for_publication = len(Collection.objects.exclude(ready_for_publication=False))
num_collections_ready_and_with_enrichments = len(Collection.published.all())
print(
    f"- Total Collections: {num_total_collections:,}\n"
    f"- Collections with Enrichment Chains: {num_collections_with_enrichments:,}\n"
    f"- Collections Ready for Publication: {num_collections_ready_for_publication:,}\n"
    f"- Collections Ready for Publication with Enrichment Chains: {num_collections_ready_and_with_enrichments:,}"
)

```

## Unique Enrichment Chains
- Unique Enrichment Chains: 133
- Number of Collections Using the Most Common Enrichment Chain: 407 (~17.3%)
- Number of Collections Using the 10 Most Common Enrichment Chains: 1,635 (~69.3%)
- Number of Collections Using a Unique Enrichment Chain: 59 (~2.5%)

```python
from library_collection.models import Collection
rich_collections = Collection.published.all()
unique_enrichments = group_collections(
    rich_collections, lambda c: c.enrichments_item)
num_enrichment_chains = len(unique_enrichments)
unique_enrichments.sort(key=lambda ue: ue['count'], reverse=True)
num_collections_using_most_common_chain = unique_enrichments[0]['count']
percent_collections_using_most_common_chain = unique_enrichments[0]['count']/len(Collection.published.all())
most_common_count = [ue['count'] for ue in unique_enrichments[:10]]
num_collections_using_10_most_common_chains = sum(most_common_count)
percent_collections_using_10_most_common_chains = sum(most_common_count)/len(Collection.published.all())
long_tail = [ue for ue in unique_enrichments if ue['count'] == 1]
num_collections_using_unique_chain = len(long_tail)
percent_collections_using_unique_chain = len(long_tail)/len(Collection.published.all())
print(
    f"- Unique Enrichment Chains: {num_enrichment_chains:,}\n"
    f"- Number of Collections Using the Most Common Enrichment Chain: "
    f"{num_collections_using_most_common_chain:,} (~{percent_collections_using_most_common_chain:.1%})\n"
    f"- Number of Collections Using the 10 Most Common Enrichment Chains: "
    f"{num_collections_using_10_most_common_chains:,} (~{percent_collections_using_10_most_common_chains:.1%})\n"
    f"- Number of Collections Using a Unique Enrichment Chain: "
    f"{num_collections_using_unique_chain:,} (~{percent_collections_using_unique_chain:.1%})"
)

```

## ID Enrichments
The vast majority of enrichment chains start with getting an identifier. id_enrichment is defined per [ucldc/avram: library_collection.models.Collection: id_enrichment(self)](https://github.com/ucldc/avram/blob/master/library_collection/models.py#L220)

- Unique ID Enrichments: 14
- Number of Collections Using the Most Common ID Enrichment: 1,429 (~61%)
- Number of Collections Using a Unique ID Enrichment: 2
#### List of ID Enrichments and Count of Collections:
| ID Enrichment | Count of Collections |
| --- | --- |
| /select-id?prop=id | 1429 |
| /select-oac-id | 570 |
| /select-id?prop=uid | 278 |
| /select-cmis-atom-id | 21 |
| /select-preservica-id | 18 |
| None | 15 |
| /select-id?prop=metadata/identifier | 7 |
| select-id?prop=id | 6 |
| select-oac-id | 4 |
| /select-id?prop=PID | 3 |
| /select-id?prop=identifier | 3 |
| /csl-marc-id | 2 |
| /ucsb-aleph-marc-id | 1 |
| /sfpl-marc-id | 1 |


```python
from library_collection.models import Collection
rich_collections = Collection.published.all()
unique_id_enrichments = (rich_collections, lambda c: c.id_enrichment)
num_id_enrichments = len(unique_id_enrichments)
unique_id_enrichments.sort(key=lambda ue: ue['count'], reverse=True)
num_collections_using_most_common_id_enrichment = unique_id_enrichments[0]['count']
percent_collections_using_most_common_chain = unique_id_enrichments[0]['count']/len(Collection.published.all())
long_tail = [ue for ue in unique_id_enrichments if ue['count'] == 1]
num_collections_using_unique_id_enrichment = len(long_tail)
table_view = ""
for ue in unique_id_enrichments:
    table_view = f"{table_view}| {ue['id_enrichment']} | {ue['count']} |\n"

print(
    f"- Unique ID Enrichments: {num_id_enrichments:,}\n"
    f"- Number of Collections Using the Most Common ID Enrichment: "
    f"{num_collections_using_most_common_id_enrichment:,} (~{percent_collections_using_most_common_chain:.0%})\n"
    f"- Number of Collections Using a Unique ID Enrichment: {num_collections_using_unique_id_enrichment:,}\n"
    f"#### List of ID Enrichments and Count of Collections:\n"
    "| ID Enrichment | Count of Collections |\n"
    "| --- | --- |\n"
    f"{table_view}"
)

```