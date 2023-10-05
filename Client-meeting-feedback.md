All the feedback and meetings will be mentioned here

# Feedback
## 21/09/2023 Objective confirmation

### What should we as a team achieve?
* exploratory analysis.
* and model that can model the chemicals.
* oxygen is the target and others influence it as features.
* you include the other factors as influencers to the oxygen.
* you can make it complex using different factors.
* in the future if we have enough time to do so.
* Or predict the length of injecting the oxygen and duration and predict which factors affect turning it on.

### What do you want to see at the end of the project(Deliverable)?
A model and analysis of the relationships between oxygen and other factors.

### Notes:

* "The focus changes in this project from focusing on pollutants as a target to oxygen"
* Oxygen is crucial to remove the Ammonium
* Bacteria help to remove the phosphate from water.
* there is a relationship between the nitrate and the ammonium.
* calculate the lags between features.
* We can consider that the whole treatment is in the data we have.
* we need to have a more dynamic way of knowing how much oxygen should be injected
* look at the outliers for instance and look at dry days at what the patterns on oxygen look like.
* focus on the precipitations because we expect the oxygen to be affected.

***
## 05/10/2023 Demo / Feedback session
* seasonal decomposition is considerable
* frequency can be resampled up to 1 hour
* 1st step is trying to mirror how the twin works
* notable mention the relation between the oxygen and ammonium 
* tanks are accumulatable
* the ammonium in tanks should be lower when water is released
* daily average for ammonia in each tank 
* oxygen is considered as target
* ammonium is one of the main considered triggers when it comes to blowers on/off state
* precipitation can optionally be under consideration to be added as feature
* + output prediction model (based on the oxygen predicted considering ammonium levels (+ pollutants))
