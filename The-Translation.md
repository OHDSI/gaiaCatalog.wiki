> [!NOTE]
> Translation here goes from a StatisticalVariable to the OMOP CDM. There are several topics...
## Time Period 
A StatisticalVariable has a timePeriod specified in [ISO 8601 format](https://en.wikipedia.org/wiki/ISO_8601). Using that format you can say that a variable is a time series. You can say that:

- a **_measuredProperty_** like maximum temperature or the PM2.5 concentration has been aggregated
- the aggregation is, for example, an average **_statistic_** 
- the aggregation occurs over an _**interval**_ such as a day, a month or a year
- and that this aggregation is observed so many times **_repeatedly_**

A timePeriod like this could be represented by a record in an external_exposure_era table in the OMOP CDM that groups all the individual observations. It would be created automatically just like other OMOP CDM era tables are

The external_exposure_era table might be defined as follows:

- external_exposure_era_id 
- external_exposure_era_concept_id corresponding to the concept_id of the measuredProperty
- external_exposure_era_statistic_concept_id corresponding to the concept_id of a measuredProperty statistic like "average"
- external_exposure_era_interval_concept_id like, for example, "monthly" or "yearly"
- external_exposure_era_start_date corresponding to when, for example, the observation of monthly averages begins
- external_exposure_era_number_of_observations as determined by the computer like the number of monthly average observations
- external_exposure_era_number_of_observation_gaps as determined by the computer like the number of gaps between these observations
- external_exposure_era_trend takes a value_as_concept_id






