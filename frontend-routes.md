# Frontend routes

***
The components are organised as follows: 
* `Root`
    * App
        * NavBar
            * Small SearchBox
        * (components)
        * Footer

The following routes, defined in `App`, will render component between `NavBar` and `Footer` 
* `/`
    * Splash
    * SearchBox
        * Spot
        * Date 
        * Camping type
* `/login`
    * SessionForm
* `/signup`
    * SessionForm
* `/user/:userId`
    * ProfileComponent 
        * trips
        * saves
        * reviews
* `/search`
    * SortBox
    * ResultsComponent
    * MapComponent
* `/states`
    * ResultsComponent
    * `/campsite`
        * CampsiteShow
        * BookingForm 
    