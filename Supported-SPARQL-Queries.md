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
 FILTER (?evaluationDate < "2014-05-23T10:20:13+05:30"^^xsd:dateTime)} 
LIMIT 1000
```