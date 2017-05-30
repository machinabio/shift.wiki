Inspired by NodeJs, Shift also follows many of it's paradigms.

shift.JSON - Analagous to package.js
```
{
  "name": "xhr",   // designs are identified as "authorId/name"
  "description" : "This is a really cool thing",
  "tags" : { "amputationLevel": "xra", "arbitraryTagX": "lame" },
  "dependancies": [ "machinabio/valve" : "0.0.1",
                    "machinabio/valve" : "0.0.1",
                    "machinabio/valve" : "0.0.1"
                  ],
  "parameters": {  { "name": "handedness", "type": "enum", "values" : [ "l", "r"] } ,
                   { "name": "c1", "type": "range", "floor" : 12.0, "ceiling":  18.0, "step": 0.5 } ,
                } ,
  "environments" : { "production", "staging", "qa.1" }, 
  "manifest" : "asdf",  //  (optional) design entrypoint. default is "manifest" in the same folder.
  "plan" : "qwerty",  //  (optional) script to execute when building. default is "plan.js" in the same folder.
  "version" : "0.0.1",
  "license" : "GPL",
  "author" : { "name" : "Albert E.", "email", "smartypants@heaven.abo.ve", "id" , "<shiftID>" }, // not used for lookups, just descriptive
  "contributors" : [ { "name" : "Wayne Newton", "email", "dankeshane@heaven.abo.ve", "id" , "<anotherShiftID>" }, // not used for lookups, just descriptive
  "config" : { }, // the config object is available to the main script. This object is merged with the config settings passed in at runtime to create the actual configuration passed to the main script.
  "engine" : "fusion360"
}
```

