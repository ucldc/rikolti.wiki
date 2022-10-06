# Unique Enrichment Chains 
[Last Updated Oct 5, 2022]

- Total Collections: 27,797 
- Collections with Enrichment Chains: 3,184 
- Collections Ready for Publication: 2,358
- Collections Ready for Publication with Enrichment Chains: 2,358
- Unique Enrichment Chains: 133
- Number of Collections Using the Most Common Enrichment Chain: 407 (~17%)
- Number of Collections Using the 10 Most Common Enrichment Chains: 1,635 (69%)
- Number of Collections Using a Unique Enrichment Chain: 59 (2.5%)

From the Collection Registry machine:
```shell
python manage.py shell
```
```python
from library_collection.models import Collection
```
```python
# Total Collections: 27,797
len(Collection.objects.all())
```
```python
# Collections with Enrichment Chains: 3,184
len(Collection.objects.exclude(enrichments_item__exact=''))
```
```python
# Collections Ready for Publication: 2,358
len(Collection.objects.exclude(ready_for_publication=False))
```
```python
# Collections Ready for Publication with Enrichment Chains: 2,358
len(Collection.published.all())
```
```python
# Unique Enrichment Chains: 133
unique_enrichments = []
rich_collections = Collection.published.all()
while len(rich_collections) > 0:
    remainder = []
    matched = []
    enrichment = rich_collections[0].enrichments_item
    for collection in rich_collections:
        if collection.enrichments_item == enrichment:
            matched.append(collection)
        else:
            remainder.append(collection)
    unique_enrichments.append({'enrichment_string': enrichment, 'collections': matched, 'count': len(matched)})
    rich_collections = remainder

len(unique_enrichments)
```
```python
# Number of Collections Using the Most Common Enrichment Chain: 407 (17%)
unique_enrichments.sort(key=lambda ue: ue['count'], reverse=True)
unique_enrichments[0]['count']
unique_enrichments[0]['count']/len(Collection.published.all())
```
```python
# Number of Collections Using the 10 Most Common Enrichment Chains: 1,635 (69%)
most_common_count = [ue['count'] for ue in unique_enrichments[:10]]
most_common_count
# >>> [407, 243, 217, 160, 138, 131, 123, 76, 71, 69]
sum(most_common_count)
sum(most_common_count)/len(Collection.published.all())
```
```python
# Number of Collections Using a Unique Enrichment Chain: 59 (2.5%)
long_tail = [ue for ue in unique_enrichments if ue['count'] == 1]
len(long_tail)
len(long_tail)/len(Collection.published.all())
```