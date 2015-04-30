Get all datasets at the particular data range.
```
select ?datasetName ?evaluationDate ?ckanCatalogName where 
{?statResult a ldso:StatResult.
 ?statResult dc:modified ?evaluationDate.
 ?statResult foaf:primaryTopic ?dataset.
 ?dataset dc:identifier ?datasetName.
 ?dataset dc:isPartOf ?ckanCatalog.
 ?ckanCatalog dc:identifier ?ckanCatalogName. 
 FILTER (?evaluationDate < "2012-01-01T00:00:00+00:00"^^xsd:dateTime && ?evaluationDate > "2011-02-01T00:00:00+00:00"^^xsd:dateTime)}
```