# ctx.meta

Example meta returned from datasource. Note the comments.

```
"_cts": {
    "id": "_cts",
    "n": "Created On",
    "dt": "UX5ubkQwriHcRWJQ",
    "t": "UX5ubkQwriHcRWJQ"
}, 
"_cuid": {
    "id": "_cuid",
    "n": "Created By",
    "dt": "UX5ttUQwriHcRWJO",
    "t": "UX5ttUQwriHcRWJO",
    "a": "UPPA4kQwriXQUhkK"
}, 
"_fs": {
    "id": "_fs",
    "n": "Status",
    "dt": "UX5ttUQwriHcRWJO",
    "t": "UX5ttUQwriHcRWJO"
}, 
"_id": {
    "id": "_id",
    "n": "Document",
    "dt": "UfqETEQwriIoVQBS",
    "t": "UfqETEQwriIoVQBS"
}, 
"_r": {
    "id": "_r",
    "n": "Room",
    "dt": "UX5ttUQwriHcRWJO",
    "t": "UX5ttUQwriHcRWJO",
    "a": "UPPMbUQwriXQQJXX"
},
"_uts": {
    "id": "_uts",
    "n": "Updated On",
    "dt": "UX5ubkQwriHcRWJQ",
    "t": "UX5ubkQwriHcRWJQ"
},
"_uuid": {
    "id": "_uuid",
    "n": "Updated By",
    "dt": "UX5ttUQwriHcRWJO",
    "t": "UX5ttUQwriHcRWJO",
    "a": "UPPA4kQwriXQUhkK"
},
"c5": { 
    "id": "c5",
    "n": "Duties", // name of repeatable container
    "dt": "U1TJZNWR2xd8J3d2",
    "notFld": true, // is a repeatable container (there is no such thing as an unrepeatable container)
    "t": "U1TJZNWR2xd8J3d2"
},
"f11": {
    "id": "f11",
    "n": "Balance",
    "dt": "UX5uf0QwriHcRWJR",
    "t": "UX5uf0QwriHcRWJR",
    "ct": "UPOQfEQwrhzcdQ3Q"
},
"f16": { 
    "a": "VO_xfdWR3w2gTpaN" // field is doclinked to this appId
    "id": "f16.f2",
    "n": "Dept > Name",
    "dt": "UnxIGaxLCw6EI89D",
    "t": "UnxIGaxLCw6EI89D",
    "ct": "VPPOQ9WR3wyYhboI"
},
"f18": {
    "id": "f18",
    "n": "Phone",
    "dt": "UX5ttUQwriHcRWJO",
    "t": "UX5ttUQwriHcRWJO",
    "ct": "UNjxfUQwrh-0zJ_J",
    "multi": true // is a repeatable field
},
"f19": {
    "id": "f19",
    "n": "Duty",
    "dt": "UX5ttUQwriHcRWJO",
    "t": "UX5ttUQwriHcRWJO"
    "ct": "UNjxfUQwrh-0zJ_J",
    "c": "c5", // belongs to a repeatable container
},
"f20": { // this field is a repeatable field that belongs to a repeatable container
    "id": "f20",
    "n": "Details", 
    "dt": "UX5ttUQwriHcRWJO",
    "t": "UX5ttUQwriHcRWJO",
    "ct": "UNjxfUQwrh-0zJ_J",
    "c": "c5", // belongs to a repeatable container
    "multi": true // is a repeatable field
},
"f3": {
    "id": "f3",
    "n": "Designation",
    "dt": "UX5ttUQwriHcRWJO",
    "t": "UX5ttUQwriHcRWJO",
    "ct": "UNjxfUQwrh-0zJ_J"
},
"f5": {
    "id": "f5",
    "n": "First Name",
    "dt": "UX5ttUQwriHcRWJO",
    "t": "UX5ttUQwriHcRWJO",
    "ct": "UNjxfUQwrh-0zJ_J"
},
"f6": {
    "id": "f6",
    "n": "Last Name",
    "dt": "UX5ttUQwriHcRWJO",
    "t": "UX5ttUQwriHcRWJO",
    "ct": "UNjxfUQwrh-0zJ_J"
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
Callback fires when clicking Save on pop-up settings or when unfocusing side-panel settings, or when another control that consumes the same DS does the same thing. The argument of the callback is the meta of the consumed DS. (Proposal: Anas thinks the first clause should be under spec.onSaveSettings since the rest is really for the Grid's DS producer functionality.)

## DataSource APIs

### Example
```
ds(function(ds){ 
	console.log('list:', ds.list()) // list all datasources available
})
```

### ds(callback)
###### callback
Before you can use datasource API functions, the system needs to ready itself. The callback will trigger once it is ready. This callback has one parameter which is the namespace that holds all the datasource API functions. 

### info()
###### Return
An object containing information about the datasource the control is currently consuming.

### fields()
###### Return
An object containing all the fields of the datasource the control is currently consuming. The fields also includes those joined from other datasources. The root datasource is under 'This' while the joined datasources are under their respective datasource ids. Below is an example of the information returned per field.

```
{
   _appId: "VOwrn9WR3xP0zdxk",
   _ct: "UNjxfUQwrh-0zJ_J",
   _dt: "UX5ttUQwriHcRWJO",
   _fldId: "f19",
   _joinId: null,
   c: "c5",
   id: "f19",
   multi: undefined,
   n: "Duty",
   xid: "f19"
}
```

### setMap(mapping [,callback])
###### mapping
Set the mapfield of the control according to the mapping. The keys correspond to the mapfield ids and the property value is an array of the fields you want mapped. For example, if your control have x and y as mapfields, then you can map fields of the currently consumed datasource by retrieving the fields with ds.fields() and then putting the field objects into the mapping object so that mapping = {x: [f1, f2], y: [f3]}.

### getMap(callback)
###### callback
The first argument will be an error message if it failed to get the mapping. The second argument is the mapping your control is currently using.

### list()
###### Return
Returns an array of info on all datasources that exist in the page/form.

### consumeData(viewState [,callback])
###### viewState
The viewstate of the query for the data.

###### callback
Callback argument returns an observable of the data. The developer is often expected to subscribe to this observable.