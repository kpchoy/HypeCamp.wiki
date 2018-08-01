## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/campsite`
  + `CampIndex`
    + `CampIndexItem`
+ `/users/:userId`
  + `ProfileComponent`
  + `CampIndex`
    + `CampIndexItem`
+ `/camps/new`
  + `CampForm`
+ `/camps/:campId`
  + `CampShow`
+ `/camp/:campId/edit`
  + `CampForm`
+ `/camp/:campId/edit`
  + `CampForm`