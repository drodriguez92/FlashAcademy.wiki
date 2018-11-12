# Frontend Routes
Our components are organized as follows:
* `Root` 
    * `App`
         * `NavBar`
         * (main component goes here)
         * Footer

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
    * `Splash`

* `/login`
    * `SessionForm`

* `/signup`
    * `SessionForm` 

* `/decks`
    * `DeckIndex`
         * `DeckIndexItem`

* `/users/user:Id`
    * `ProfileComponent`
    * `DeckIndex`
         * `DeckIndexItem`

* `/decks/new`
    * `DeckForm`

* `/decks/:deckId`
    * `DeckShow` 

* `/decks/:deckId/edit`
    * `DeckForm` 

