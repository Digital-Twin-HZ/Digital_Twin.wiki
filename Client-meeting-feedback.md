# Feedback

All the feedback and meetings will be mentioned here
***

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
## 05/10/2023 Demo & Feedback
* seasonal decomposition is considerable
* frequency can be resampled up to 1 hour
* 1st step is trying to mirror how the twin works
* notable mention of the relation between oxygen and ammonium 
* tanks are accumulative
* the ammonium in tanks should be lower when water is released
* daily average for ammonia in each tank 
* oxygen is considered the target
* ammonium is one of the main considered triggers when it comes to blowers on/off state
* precipitation can optionally be under consideration to be added as a feature
* output prediction model (based on the oxygen predicted considering ammonium levels (+ pollutants))

***

## 18-10-2023 | WWTP Facility Visit Report:

During our recent visit to the wastewater treatment plant (WWTP) located in Ede, we had the opportunity to interact with the facility's operators and gain insights into their water purification processes for various municipalities.

Here are the key takeaways from our visit:

__Water Quality Information Gap:__ 
Unfortunately, the operators were unable to provide us with precise details about pollutant levels required to meet water quality standards. This information was not readily available to them.

__External Control System:__ 
The entire control system responsible for activating and deactivating the oxygen blowers was designed and installed by an external company. As a result, the WWTP operators could not provide specific details about the triggers for turning the blowers on and off. However, they were aware that ammonium levels played a crucial role as triggers, though they could not confirm this definitively.

__Sensor Locations and Delays:__ 
The distances between key sensors and their respective targets were as follows:

* From the oxygen sensor to the ammonium sensor: 10-8 meters (water flow rate: 30 cm/s)
* From the oxygen sensor to other pollutant sensors: 12-10 meters (water flow rate: 30 cm/s)
* Importantly, there were no significant delays observed between the recorded data from these sensors due to the relatively short distances involved. The short distance minimized any potential delay, ensuring accurate one-minute recordings.

__Calculation Information Unavailable:__ 
Unfortunately, we were unable to access any calculations or formulas used in the control system's design, as this information was not made available to us by the external company responsible for the system's construction. Additionally, obtaining answers or information from this external company may be a lengthy and time-consuming process.

***

## 02-11-2023 | Demo & Catch-up:
__Bente:__
I'd be interesting in looking at the implemented deep learning architecture you've applied. So a sequential model (is usually a feed forward model) uses dense layers and I'm assuming some convolutional ones as well? It is a good start, however I'd urge you to look into recurrent architecture (using LSTM layers / GRU layers or simple recurrent layers) because recurrent architectures are specifically designed to capture time patterns well. They are designed to 'memorize' patterns whereas a sequential model does not.
 
For the entire Team as I'd like to add some important deliverable requirements as your client: 
- The presentations mentions challenges of the experts in the plant (interesting for Bron Data work package), please explain what these challenges are.
- Data Quality: list the information and challenges you are facing right now preferably using a schematic as a guideline to visualize the WWPT, what you now know (how it works, which sensors are where, measured when) but also locate bottle necks on that map / schematic as far as you can.
This is the schematic plan of the WWTP, I've already marked some of the sensors of interest on page 4 (unfortunately the map is in Dutch, so if the team needs help translating let Sophie or me know.)

***