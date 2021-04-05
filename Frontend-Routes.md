* `/`
     * SPLASHPAGE
        * `header`
           * `NavBar`
              * `LoginLink`
              * `SignUpLink`
              * `LogoutLink`
        * `SplashPhoto`
        * `SearhForm`
        * `Footer`
           * `Credits`
           * `Personal Info`
***

* `/login`
     * `SessionForm`
     * `SignUpLink`

***

* `/signup`
     * `SessionForm`
     * `LoginLink

***

* `/trails
   *TRAILINDEXPAGE
      * `header`
           * `NavBar`
              * `LoginLink`
              * `SignUpLink`
              * `LogoutLink`
     * `SearchForm`
     * `trailIndex`
     * `trailIndexMap`
     


***

* `/trails/:trailId`
   *TRAILSHOWPAGE
     * `trailComponent`
          * `reviewIndex`
              * `reviewItem`
          * `mapboxElement`
               * `waypointItem`

***

* `/trail/:trailId/waypoint/new`
     * `mapboxElement`
          * `waypointForm`

***

* `/trail/:trailId/review/new`
     * `reviewForm`