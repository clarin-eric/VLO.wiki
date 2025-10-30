To add a new field to the VLO, it needs to be added to both the Solr and VLO configurations. Specifically, the following files need to be adapted:

* Solr: (in [VLO project](https://github.com/clarin-eric/VLO)):
  * [solr-home/vlo-index/conf/managed-schema](https://github.com/clarin-eric/VLO/blob/master/vlo-solr/solr-home/vlo-index/conf/managed-schema)
    * Add a `field` element, e.g. `<field name="{{NAME OF NEW FIELD}}" type="string" termVectors="true" multiValued="true" indexed="true" stored="true"/>`
      * Adapt the type and options in the attributes to the requirements and intended usage of the new field, taking into account that the settings may affect the performance of Solr at index and querying time.
* VLO-mapping:
  * [config/facetsConfiguration.xml](https://github.com/clarin-eric/VLO-mapping/blob/master/config/facetsConfiguration.xml)
    * Add a `facet` element, e.g. `<facet name="{{NAME}}"><displayAs>primaryFacet</displayAs><description>...</description><definition>...</definition></facet>`
  * [mapping/facetConcepts.xml](https://github.com/clarin-eric/VLO-mapping/blob/master/mapping/facetConcepts.xml)
    * Add a `facetConcept` elemenet, e.g. `<facetConcept name="{{NAME}}"><concept>...</concept></facetConcept>`