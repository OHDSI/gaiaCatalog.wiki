There is a class of data points that are not the place-based observations made by "sensors" like satellites, IoT and some CDEs. Instead they are _**statistics**_ based on these observations. Examples of statistics include the 95th percentile of 24 hour rainfall, daily PM2.5, the ERA5 climate reanalysis dataset that provides _**hourly estimates**_ of a large number of atmospheric, land, and oceanic climate variables drawn from the observations of the Copernicus satellite as well as various [SDoH indices](http://www.ncbi.nlm.nih.gov/books/NBK592585/).

In a schema.org Dataset these statistics are represented by a [StatisticalVariable](https://schema.org/StatisticalVariable).

StatisticalVariable is in the "new" schema.org area, so its use is not entirely settled. So far it looks like this.

* there is something that the StatisticalVariable is "statisticizing": it is the **_measuredProperty_** like precipitation
* there is the "statisticizer": it performs a calculation/operation on a set of measuredProperty observations and has a **_statType_** like the mode or mean

> [!TIP]
> See [statistic](https://bioportal.bioontology.org/ontologies/STATO?p=classes&conceptid=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FSTATO_0000039) in the [Statistics Ontology](https://bioportal.bioontology.org/ontologies/STATO) (STATO) for a thoughtful set of statistical terms

The statistic may not be constrained. Typically though statistics have at least two constraintProperties. 

* one **_constraintProperty_** breaks out the statistic by its _**spatial coverage**_ which is represented in terms of [GeoCoordinates](https://schema.org/GeoCoordinates) (longitude and latitude) or a [GeoShape](https://schema.org/GeoShape) -- one GeoCoordinates or GeoShape for each separate place that is specified in the spatial coverage
* the other **_constraintProperty_** breaks out the statistic by its _**temporal coverage**_ which is expressed in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format

> [!NOTE]
> An ISO 8601 expression is able to _**completely**_ represent a _**time series**_

Besides these two constraintProperties, a statistic may take other dimensions as well. Like urban/rural.

> [!IMPORTANT]
> Depending on the consistency of their constraintProperties, a collection of StatisticalVariables can be translated into an [SDMX Information Model](https://sdmx.org/wp-content/uploads/SDMX_2-1_SECTION_2_InformationModel_2020-07.pdf) and/or the [RDF Data Cube Vocabulary](https://www.w3.org/TR/vocab-data-cube/). Alternatively, data cubes and their StatisticalVariables can become part of the OMOP CDM through the OHDSI GIS extension

> [!TIP]
> Review the [GaiaCatalog guide](https://github.com/OHDSI/gaiaCatalog/blob/main/examples/data/gaia_catalog_guide.md) and a [reference Dataset entry](https://github.com/OHDSI/gaiaCatalog/blob/main/examples/data/hiv_and_climate_change.json) -- both still works in progress -- for more detail
