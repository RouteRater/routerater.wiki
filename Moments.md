##Rate My Moment
Did you have a good or bad experience whilst cycling? Our rating system is very simple:

|Rating|Icon|Description|
|---|:---:|---|
|![1star](images/star_sm_yellow.png)![1star](images/star_sm_yellow.png)![1star](images/star_sm_yellow.png)|![happy](images/happy_sm.png)|happy|
|![1star](images/star_sm_yellow.png)![1star](images/star_sm_yellow.png)|![ok](images/neutral_sm.png)|neutral|
|![1star](images/star_sm_yellow.png)|![sad](images/sad_sm.png)|unhappy|


##Moment Types

The following Moment Types can be used to describe a place encountered or an experience whilst cycling.

|Icon|Moment Type|
|:---:|---|
|![cafe](images/icon_cafe.png)|Food and drink<br>e.g. stopped at a cafe, ice-cream van|
|![destinations](images/icon_destinations.png)|Place of interest<br>e.g. museum, building of historical interest|
|![congestion](images/icon_congestion.png)|Beware traffic, e.g. busy road junction|
|![steps](images/icon_steps.png)|Steps|
|![obstructions](images/icon_obstructions.png)|Obstruction, Barricade|
|![uneven road](images/icon_unevenroad.png)|Uneven Road|
|![road junction](images/icon_junction.png)|Road Junction|
|![bike shops](images/icon_bikeshops.png)|Bike Shop, place where you can get help fixing problems with bike.|


###Context sensitive Moment Types

The menu of icons representing type of moment is context sensitive; each moment type is weighted according to whether it represents a good or bad experience, so that the icons are presented to user in an order influenced by whether the user has previously rated the moment as good, bad or neutral.

For example, stopping for a cake at a cafe could be weighted 1 to represent a happy moment.

|![happy](images/happy_sm.png)|![ok](images/neutral_sm.png)|![sad](images/sad_sm.png)|
|:---:|:---:|:---:|
|1|2|3|
|![cafe](images/icon_cafe.png)|![destinations](images/icon_destinations.png)|![congestion](images/icon_congestion.png)|

The context algorithm could also potentially take into account the last moment types selected by the user, to promote the user's most common types of moment to the front of the menu. (This would require user-specific local storage, cookie-type memory or a user account login.)

A 'More' button gives access to all the possible moment types.


###Additional Descriptions

The original concept centred around keeping the experience of using the app as simple and direct as possible, hence the idea of having a small default set of very generic moment types.

However there are many things cyclists (of all abilities) would want to report or know about, and these could be captured in a more detailed UI, for example:

* Accident
  * Near-miss
    * Bus/tram
    * Car
    * Taxi
    * Van/truck
    * Bicycle
    * Other
  * Collision/Road-traffic accident
    * Bus/tram
    * Car
    * Taxi
    * Van/truck
    * Bicycle
    * Other
* Intersection
  * Busy
  * Confusing/badly signed
* Road/track segment
  * Busy/fast traffic
  * Quiet traffic
  * Uneven surface
  * Speed bump/traffic calming measures
  * Underpass/subway
* Cycle lane
  * Good
  * Street furniture in bike lane e.g. bollard or sign post
  * Obstruction in bike lane or cycle-path e.g. car, rubbish, overgrown foliage
  * Confusing layout
  * Narrow/Pinch points, gates
* Other
  * Cycle-friendly cafe
  * Cycle-friendly pub

###Compatibility with CycleStreets

CycleStreets provides an API which would enable us to share moment data. To make our moment data compatible with CycleStreets, an equivalence between Route Rater moment types and CycleStreets Photo Categories would need to be defined.

The table here [http://www.cyclestreets.net/photomap/help/category/](http://www.cyclestreets.net/photomap/help/category/) summarises the current categories of photos used in CycleStreets Photomap.


|Icon|Name|CycleStreets|
|:---:|---|---|
|![cafe](images/icon_cafe.png)|icon_cafe.png|-|
|![pub](images/icon_pub.png)|icon_pub.png|-|
|![destination](images/icon_destinations.png)|icon_destinations.png|destinations|
|![congestion](images/icon_congestion.png)|icon_congestion.png|congestion|
|![steps](images/icon_steps.png)|icon_steps.png|-|
|![obstructions](images/icon_obstructions.png)|icon_obstructions.png|obstructions|
|![uneven road](images/icon_unevenroad.png)|icon_unevenroad.png|-|
|![potholes](images/icon_potholes.png)|icon_potholes.png|potholes|
|![junction](images/icon_junction.png)|icon_junction.png|-|
|![bikeshops](images/icon_bikeshops.png)|icon_bikeshops.png|bikeshops|
|![lighting](images/icon_lighting.png)|icon_lighting.png|-|
|![cycleway](images/icon_cycleways.png)|icon_cycleways.png|cycleways|
|![incident](images/icon_incident.png)|icon_incident.png|-|
|![signs](images/icon_signs.png)|icon_signs.png|-|


CycleStreets also publish the number of photos submitted in each categeory, here [http://www.cyclestreets.net/photos/categories/](http://www.cyclestreets.net/photos/categories/)