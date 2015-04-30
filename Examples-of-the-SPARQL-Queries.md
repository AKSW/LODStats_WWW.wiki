Get all datasets at the particular data range.
```
PREFIX ldso: <http://lodstats.aksw.org/ontology/ldso.owl#>
PREFIX dc: <http://purl.org/dc/terms/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

select ?datasetName ?evaluationDate ?ckanCatalogName where 
{?statResult a ldso:StatResult.
 ?statResult dc:modified ?evaluationDate.
 ?statResult foaf:primaryTopic ?dataset.
 ?dataset dc:identifier ?datasetName.
 ?dataset dc:isPartOf ?ckanCatalog.
 ?ckanCatalog dc:identifier ?ckanCatalogName. 
 FILTER (?evaluationDate < "2012-01-01T00:00:00+00:00"^^xsd:dateTime && ?evaluationDate > "2011-02-01T00:00:00+00:00"^^xsd:dateTime)}
```

Get all datasets with errors in particular time range.
```
PREFIX ldso: <http://lodstats.aksw.org/ontology/ldso.owl#>
PREFIX dc: <http://purl.org/dc/terms/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

select ?datasetName where 
{?statResult a ldso:StatResult.
 ?statResult dc:modified ?evaluationDate.
 ?statResult foaf:primaryTopic ?dataset.
 ?statResult ldso:hasErrors "1"^^xsd:int.
 ?dataset dc:identifier ?datasetName.
 ?dataset dc:isPartOf ?ckanCatalog.
 ?ckanCatalog dc:identifier ?ckanCatalogName. 
 FILTER (?evaluationDate < "2016-01-01T00:00:00+00:00"^^xsd:dateTime && ?evaluationDate > "2015-02-01T00:00:00+00:00"^^xsd:dateTime)}
```