There is a class of data points that are not the place-based observations made by "sensors" like satellites, IoT and some CDEs. Instead they are aggregates of these observations. Examples of aggregates include the 95th percentile of 24 hour rainfall, daily PM2.5, the ERA5 climate reanalysis dataset that provides hourly estimates of a large number of atmospheric, land, and oceanic climate variables drawn from the observations of the Copernicus satellite and various SDoH indices.

In a schema.org Dataset these aggregates are represented by a [StatisticalVariable](https://schema.org/StatisticalVariable).

StatisticalVariable is in the "new" schema.org area, so its use is not entirely settled. So far it looks like this.

* there is something that the StatisticalVariable is aggregating: it is the **_measuredProperty_**
* there is the aggregator: the **_statType_**

Together they produce an **_aggregation_**.

The aggregation may not be constrained. Typically though aggregations have at least two constraintProperties. 

* one **_constraintProperty_** describes the _**spatial coverage**_ of the StatisticalVariable
* the other **_constraintProperty_** describes the _**temporal coverage**_ of the StatisticalVariable

Both of these constraintProperties can be complex.
