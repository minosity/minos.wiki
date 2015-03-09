# ctx.meta

Example meta returned from datasource. Note the comments.

```
{
    "id": "VOwrn9WR3xP0zdxk",
    "ok": true,
    "data": {
        "a": [],
        "c": [],
        "d": []
    },
    "meta": [{
        "id": "_cts",
        "n": "Created On",
        "dt": "UX5ubkQwriHcRWJQ",
        "t": "UX5ubkQwriHcRWJQ"
    }, {
        "id": "_cuid",
        "n": "Created By",
        "dt": "UX5ttUQwriHcRWJO",
        "t": "UX5ttUQwriHcRWJO",
        "a": "UPPA4kQwriXQUhkK"
    }, {
        "id": "_fs",
        "n": "Status",
        "dt": "UX5ttUQwriHcRWJO",
        "t": "UX5ttUQwriHcRWJO"
    }, {
        "id": "_id",
        "n": "Document",
        "dt": "UfqETEQwriIoVQBS",
        "t": "UfqETEQwriIoVQBS"
    }, {
        "id": "_r",
        "n": "Room",
        "dt": "UX5ttUQwriHcRWJO",
        "t": "UX5ttUQwriHcRWJO",
        "a": "UPPMbUQwriXQQJXX"
    }, {
        "id": "_uts",
        "n": "Updated On",
        "dt": "UX5ubkQwriHcRWJQ",
        "t": "UX5ubkQwriHcRWJQ"
    }, {
        "id": "_uuid",
        "n": "Updated By",
        "dt": "UX5ttUQwriHcRWJO",
        "t": "UX5ttUQwriHcRWJO",
        "a": "UPPA4kQwriXQUhkK"
    }, { 
        "id": "c5",
        "n": "Duties", // name of repeatable container
        "dt": "U1TJZNWR2xd8J3d2",
        "notFld": true, // is a repeatable container (there is no such thing as an unrepeatable container)
        "t": "U1TJZNWR2xd8J3d2"
    }, {
        "id": "f11",
        "n": "Balance",
        "dt": "UX5uf0QwriHcRWJR",
        "t": "UX5uf0QwriHcRWJR",
        "ct": "UPOQfEQwrhzcdQ3Q"
    }, {
        "id": "f16",
        "n": "Department",
        "dt": "UnxIGaxLCw6EI89D",
        "t": "UnxIGaxLCw6EI89D",
        "ct": "VPPOQ9WR3wyYhboI"
    }, {
        "id": "f18",
        "n": "Phone",
        "dt": "UX5ttUQwriHcRWJO",
        "t": "UX5ttUQwriHcRWJO",
        "ct": "UNjxfUQwrh-0zJ_J",
        "multi": true // is a repeatable field
    }, {
        "id": "f19",
        "n": "Duty",
        "dt": "UX5ttUQwriHcRWJO",
        "t": "UX5ttUQwriHcRWJO"
        "ct": "UNjxfUQwrh-0zJ_J",
        "c": "c5", // belongs to repeatable container c5
    }, { // this field is a repeatable field that belongs to a repeatable container
        "id": "f20",
        "n": "Details", 
        "dt": "UX5ttUQwriHcRWJO",
        "t": "UX5ttUQwriHcRWJO",
        "ct": "UNjxfUQwrh-0zJ_J",
        "c": "c5", // belongs to repeatable container c5
        "multi": true // is a repeatable field
    }, {
        "id": "f3",
        "n": "Designation",
        "dt": "UX5ttUQwriHcRWJO",
        "t": "UX5ttUQwriHcRWJO",
        "ct": "UNjxfUQwrh-0zJ_J"
    }, {
        "id": "f5",
        "n": "First Name",
        "dt": "UX5ttUQwriHcRWJO",
        "t": "UX5ttUQwriHcRWJO",
        "ct": "UNjxfUQwrh-0zJ_J"
    }, {
        "id": "f6",
        "n": "Last Name",
        "dt": "UX5ttUQwriHcRWJO",
        "t": "UX5ttUQwriHcRWJO",
        "ct": "UNjxfUQwrh-0zJ_J"
    }],
    "total": -1
}
```

# DataSource

## Consuming a DataSource

```
var opts = {
    onData : {  
        receive: function (dt, ctx, mapFld, inst) {
            
        }, 
        change: function (dt, ctx, mapFld, inst) {

        }
    },
    map: {
        x: {
            name: ...,
            min: ...,
            max: ...,
            type: ...
        },
        ...
    },
    hideUI: true
}	
_m.consumer(spec, data, opts)
```
##### onData
onData should have two properties called receive and change. If your control is consuming a datasource, the receive function will trigger on load and the change function will trigger whenever the consumed datasource gets data.

###### data
Data.

###### ctx
Context.

###### mapfld
Mapfield.

###### inst
Box instance.

###### bIdx
Index in repeatable box.

###### cIdx
Index in repeatable container.

###### con
Data container.

##### map
How your control's mapfield maps to the consumed datasource fields.

##### hideUI
Hides the mapfield UI and the buttons to map to it. Often used in conjunction with programmatic mapping to have the control automatically do the mapping for the designer instead of having the designer do it him or herself. It is optional and defaults to false if not specified.



## Producing a DataSource

### Initialization

```
_m.publisher(spec, data, {meta: ..., follow: ... })
```
##### meta
The meta of the DataSource.

##### follow
Optional. Set to true if your control will be both a consumer and a producer, and its producer's meta is dependent on its consumer's meta. The setting tells it to wait for the DS it consumes to be ready before initializing.

### Functions

### spec._publisher.meta(pMeta)
##### pMeta
This function programatically sets the meta of this producer to pMeta. If the meta is dependent on the consumer, set the follow option to true.

### spec._publisher.notify(pData)
##### pData
pData is an array of records that this producer will produce. Any box that consumes this producer will receive this data at the time this function is invoked.

## Box Spec

###spec._onDsChange(callback)

###### callback
Callback fires when there is a change in the DS meta. (Issue: Seems to fire when saveMeta is triggered, which can happen when clicking Save on pop-up settings or unfocusing side-panel settings, even though the meta has no change.)

## DataSource APIs

The ds namespace holds all the datasource API functions.

### ds.ready(callback)
###### callback
This callback has no parameters. Before you can use any other functions, the datasource needs to ready itself. Once it is ready, the callback of the ready function will trigger. The callback is where you can use the other functions.

### ds.info()
###### Return
An object containing information about the datasource the control is currently consuming.

### ds.fields()
###### Return
An object containing all the fields of the datasource the control is currently consuming. The fields also includes those joined from other datasources. The root datasource is under 'This' while the joined datasources are under their respective datasource ids.

### ds.setMap(mapping [,callback])
###### mapping
Set the mapfield of the control according to the mapping. The keys correspond to the mapfield ids and the property value is an array of the fields you want mapped. For example, if your control have x and y as mapfields, then you can map fields of the currently consumed datasource by retrieving the fields with ds.fields() and then putting the field objects into the mapping object so that mapping = {x: [f1, f2], y: [f3]}.

###### callback
Triggers after the mapfields have been set.

### ds.list()
###### Return
Returns an array of info on all datasources that exist in the page/form.