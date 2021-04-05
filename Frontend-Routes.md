* `/`
     * SPLASHPAGE
        * `header`
           * `NavBar`
              * `SignInLink`
              * `SignUpLink`
              * `SignOutLink`
        * `SplashPhoto`
        * `SearhForm`
        * `Footer`
           * `Credits`
           * `Personal Info`
***

* `/login`
     * `SessionForm`

***

* `/signup`
     * `SessionForm`

***

* `/trails
     * `header`
        * `NavBar`
     * `SearchForm`
     * `trailIndex`
     


***

* `/trails/:trailId`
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