# Initialize Endpoint

The Trust interface needs basic information about the dataset in order to build the UI.  This document tracks the schema of the request.  Once the schema is stabilized here, we will build it into Pillar.

The ultimate goal here is to encapsulate everything that is searchable in the dataset.  Ultimately, the front end should build itself as flexibly as possible based on the dataset.

```
{
   filters: {
        beginning: (Date) - earliest date that will return any data,
        end: (Date) - most recent action
   },
   entities: [ // describe the ui elements needed as we are searching each of these entities
       {
          name: "comment",
          countables: [
              // numeric fields that can be shown on this entity
          ],
          filterables: [
              from: {
                  min: (Date) first entity
                  max: (Date) latest entity
              },
              // the search fields 
          ]
       }, ...
   ]
}

```





