Component organization:
* `Root`
   * `App`
      * `NavBar`
      * (main component)
      * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`:
* `/`
   * `splash` 
* `/login`
     * `SessionForm`
* `/signup`
     * `SessionForm`
* `/home`
     * `VideoIndexItem`
     * `VideoIndex`
* `/search`
     * `SearchForm`
* `/videos/:id`
     * `VideoIndexItem`
* `/playlists/:id`
     * `VideoIndexItem`
     * `PlaylistIndex`
* `/playlists/:id/:edit`
     * `VideoIndexItem`



      

