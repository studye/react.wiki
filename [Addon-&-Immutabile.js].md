


###  Immutabile.js ###
* What is a mutation? 
    * Mutations are in-place changes to data or the data structures that contain it.
    * Visible mutations 
        * either modify the data or the data structure that contains it in a way that can be noted by outside observers through the API
    * Invisible mutations 
        * changes that cannot be noted through the API 
        * caching data structures are a good example of this
        * invisible mutations can be considered side-effects
* Immutability 
    * makes a copy of such data and data structures whenever a change is required
    * note that we are already using something similar such as Array.map
    * ![](https://cdn.auth0.com/blog/immutablejs/tree.svg)
    * after data being instanced: no mutations are allowed

    ```
    var list1 = Immutable.List.of(1, 2);
    // We need to capture the result through the return value:
    // list1 is not modified!
    var list2 = list1.push(3, 4, 5);
    ```

    * benefits 
        * Locking for multithreading is no longer a problem: as data cannot change, no locks are needed to synchronize multiple threads.
        * Persistence (another key concept explored below) becomes easier.
        * Copying becomes a constant-time operation: copying is simply a matter of creating a new reference to the existing instance of a data structure.
        * deep value comparisons can become reference comparisons = interning 

    *  YOU ARE ALREADY USING AN IMMUTABLE DATA STRUCTURE: STRINGS
        * Strings in JavaScript are immutable. All methods in the String prototype perform either read operations or return new strings.
        * ![](https://cdn.auth0.com/blog/immutablejs/interning.png)
    * IMMUTABILITY AND OBJECT.FREEZE()
        * nforce certain constraints on objects and data. `Object.freeze()` marks all properties as immutable


* Persistence
   *  possibility of keeping older versions of a data structure after a new version is constructed.
   * Performing a full copy of the whole data structure is therefore suboptimal
   * perform copies of only the data (and the parts of the data structure) that need to change.
   * Partially persistent
        * data structures are those which support modifications on its newest version and read-only operations on all previous versions of the data
   * Fully persistent  
        * data structures allow reading and writing on all versions of the data. Note that in all cases, writing or modifying data implies creating a new version of the data structure.















### Reference ###
* https://facebook.github.io/immutable-js/
* https://auth0.com/blog/2016/03/23/intro-to-immutable-js/
* http://jlongster.com/Using-Immutable-Data-Structures-in-JavaScript