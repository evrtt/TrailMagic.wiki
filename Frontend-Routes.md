* `/`
     * `Splash`

***

* `/login`
     * `SessionForm`

***

* `/signup`
     * `SessionForm`

***

* `/search`
     * `SearchForm`

***

* `/locale/:localeId`
     * `localeIndex`
         * `trailItem`
     * `mapboxElement`
         * `trailLocation`

***

* `/trail/:trailId`
     * `trailComponent`
          * `reviewIndex`
              * `reviewItem`
                 * `commentIndex`
                    * `commentItem`
                 * `commentForm`
          * `mapboxElement`
               * `waypointItem`

***

* `/trail/:trailId/waypoint/new`
     * `mapboxElement`
          * `waypointForm`

***

* `/trail/:trailId/review/new`
     * `reviewForm`