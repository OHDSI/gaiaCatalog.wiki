> [!NOTE]
> Translation here goes from a [StatisticalVariable](https://schema.org/StatisticalVariable) to the [OMOP CDM](https://ohdsi.github.io/CommonDataModel/cdm54.html). There are several topics...
# Time series 
A StatisticalVariable has a timePeriod constraintProperty specified in [ISO 8601 format](https://en.wikipedia.org/wiki/ISO_8601). Using that format a StatisticalVariable can represent a _**time series**_. 

Indeed, you can say this about a StatisticalVariable:

- it has a **_measuredProperty_** like maximum temperature or the PM2.5 concentration
- its measuredProperty is the subject of a **_statistic_** like an average
- its statistic occurs over an _**interval**_ such as a day, a month or a year
- a StatisticalVariable contains a succession of statistics, one for each interval **_repetition_** that the timePeriod constraintProperty specifies

A StatisticalVariable with a timePeriod constraintProperty like this translates into _**many**_ OMOP CDM external_exposures -- one for each repetition. Proposed changes to the external_exposure table to capture the measuredProperty and the statistic through which a measuredProperty gets "statisticized" can be found [here](https://github.com/OHDSI/gaiaCatalog/issues/7?issue=OHDSI%7CgaiaCatalog%7C19). 

We propose to mark the repetition of external exposures with an external_exposure_era table in the OMOP CDM that groups all the exposures a little like the [drug_era](https://ohdsi.github.io/CommonDataModel/cdm54.html#drug_era) table which  keeps an account of its drug_exposure records. Generally speaking, OMOP CDM era tables put individual occurrence records into one or more time series, depending on their continuity.

The OMOP CDM so far has these era tables: drug_era, dose_era and condition_era.

external_exposure_era would be created automatically just like other OMOP CDM era tables are.

The external_exposure_era table might be defined as follows:

- external_exposure_era_id is a unique ID across all external exposure eras
- external_exposure_era_concept_id corresponding to the concept_id of the measuredProperty
- external_exposure_era_statistic_concept_id corresponding to the concept_id of a measuredProperty statistic like "average"
- external_exposure_era_interval_concept_id like, for example, "monthly" or "yearly"
- external_exposure_era_start_date corresponding to when, for example, the observation of monthly averages begins
- external_exposure_era_number_of_observations as determined by the computer like the number of monthly average observations
- external_exposure_era_number_of_observation_gaps as determined by the computer like the number of gaps between these observations
- external_exposure_era_trend takes a value_as_concept_id where the concept for trend needs to consider _**change**_, its _**direction**_ and whether or not that direction persists -- _**monotonicity**_ -- across the time series as discussed [here](https://towardsdatascience.com/understanding-time-series-trend-addfd9d7764e/). 
> [!NOTE]
> Each external_exposure, as we review its design, might have a foreign key that goes to a record in the external_exposure_era table

> [!WARNING]
> external_exposure_era_trend is a fact a human would have to assist a computer in completing

# Stacking eras
> [!NOTE]
> In reality, at a particular place, multiple climate and/or SDoH statistics may be in play each with their own _**trend**_ across the same time period. In the OMOP CDM we can capture the _**confluence**_ of different climate and/or SDoH statistical _**trends**_ across a time period using the [episode](https://ohdsi.github.io/CommonDataModel/cdm54.html#episode) and [episode_event](https://ohdsi.github.io/CommonDataModel/cdm54.html#episode_event) tables. In our case an episode_event corresponds to a _**statistical trend**_ and an episode may be a collection of these events.

> [!Warning]
> This section is speculative...

OMOP CDM episodes, in general, are stages/phases in the life cycle of a thing. The thing might be a disease or a treatment. In our use case it is one of the many region-specific [biomes](https://en.wikipedia.org/wiki/Biome) that are trending over time.

Episodes have these characteristics:

- episode_id is a unique identifier for each episode
- person_id is the record id of a person in the person table
- episode_concept_id might identify the thing of interest in this confluence of events
- episode_start_date
- episode_start_datetime
- episode_end_date
- episode_end_datetime
- episode_parent_id could be used to stack eras and their trends hierarchically
- episode_number can be used to order the children of a parent episode

An episode_event record has a foreign key that in our use case points to a record in the external_exposure_era table. A collection of episode_events in our use case sweeps up temporally comparable eras and their trends into an episode. The episode in our use case is a moment of the [biome](https://en.wikipedia.org/wiki/Biome). Each moment/event of the biome and its geographic region might include trends from its territorial, aquatic and/or underground ecosystems.