> [!NOTE]
> Translation here goes from a StatisticalVariable to the OMOP CDM. There are several topics...
### Time series 
A StatisticalVariable has a timePeriod specified in [ISO 8601 format](https://en.wikipedia.org/wiki/ISO_8601). Using that format you can say that a variable is a time series. You can say that:

- a **_measuredProperty_** like maximum temperature or the PM2.5 concentration has been aggregated
- the aggregation is, for example, an average **_statistic_** 
- the aggregation occurs over an _**interval**_ such as a day, a month or a year
- and that this aggregation is observed so many times **_repeatedly_**

A timePeriod like this could be represented by a record in an external_exposure_era table in the OMOP CDM that groups all the individual observations. It would be created automatically just like other OMOP CDM era tables are

The external_exposure_era table might be defined as follows:

- external_exposure_era_id is a unique ID across all external exposure eras
- external_exposure_era_concept_id corresponding to the concept_id of the measuredProperty
- external_exposure_era_statistic_concept_id corresponding to the concept_id of a measuredProperty statistic like "average"
- external_exposure_era_interval_concept_id like, for example, "monthly" or "yearly"
- external_exposure_era_start_date corresponding to when, for example, the observation of monthly averages begins
- external_exposure_era_number_of_observations as determined by the computer like the number of monthly average observations
- external_exposure_era_number_of_observation_gaps as determined by the computer like the number of gaps between these observations
- external_exposure_era_trend takes a value_as_concept_id where the concept for trend needs to consider _**change**_, its _**direction**_ and whether or not that direction persists -- _**monotonicity**_ -- across the time series as discussed [here](https://towardsdatascience.com/understanding-time-series-trend-addfd9d7764e/). 
> [!WARNING]
> external_exposure_era_trend is a fact a human would have to assist a computer in completing

### Stacking eras
> [!NOTE]
> In reality, at a particular place, multiple climate statistics may be in play across the same time period each with their own _**trend**_. In the OMOP CDM we can capture the _**confluence**_ of different climate statistic _**trends**_ across a time period in the [episode](https://ohdsi.github.io/CommonDataModel/cdm54.html#episode) and [episode_event](https://ohdsi.github.io/CommonDataModel/cdm54.html#episode_event) tables. An episode_event corresponds to a _**climate statistic trend**_ and an episode is the collection of these events.

OMOP CDM episodes, in general, have these characteristics:

- episode_id is a unique identifier for each episode
- person_id is the record id of a person in the person table
- episode_concept_id might identify the thing of interest in this confluence of events
- episode_start_date
- episode_start_datetime
- episode_end_date
- episode_end_datetime
- episode_parent_id could be used to stack eras and their trends hierarchically
- episode_number can be used to order the children of a parent episode







