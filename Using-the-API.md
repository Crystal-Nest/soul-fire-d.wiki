## Fire Manager
`FireManager` is a utility class with many methods to retrieve data from all registered `Fire`s.  
Each method comes with a Javadoc explaining its use, most are getters, here some important/useful methods are seen in more depth:
- `createCampfireBlock(String, Properties)` (in Fabric it's `Settings` instead of `Properties`)  
  Utility to create a `CampfireBlock` with the correct Fire Id.
- `isValidFireId(String)`  
  Checks if the given `String` is a valid Fire Id.  
  Does **not** check if there's a `Fire` registered with it.
- `isFireId(String)`  
  Checks if the given `String` is a valid Fire Id and if there's a `Fire` registered with it.
- `sanitizeFireId(String)`  
  Returns a valid Fire Id from the given `String`.  
  This does not ensure that a `Fire` is registered with it.
- `ensureFireId(String)`  
  Returns a valid and registered Fire Id from the given `String`.

## Set on fire
TODO

## Clear fire
TODO

## Hurt/heal entities
TODO