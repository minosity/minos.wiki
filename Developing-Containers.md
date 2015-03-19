## slot({id: ...})

#### id
The id of fields (controls or containers) to load into the slot. If not provided, the slot is considered empty.

#### Return
Returns a Slot object.

#### Return
Returns a slot, which holds containers or controls.

## dispose(slot)

#### slot
Properly disposes the slot given. 

#### 

## slot binding

Bind a slot to render the contents of the slot. If the slot is empty, then an 'Add Control/Container' button will appear for designers to add contents to the slot.

## Example: Columns in Core-Containers

#### data
```
{
	"_id": "c2",
	"_multi": "false",
	"columns": [{"id": "c3"}, {"id": "f2"}, {"id": "f3"}, {"id": "c4"}]
}
```

#### spec
```
var api = require('container-api')

spec.columns = ko.o([])

spec.addEmptyColumn = function(param) {
  var self = this,
     idx = param.idx;

  spec.columns.splice(idx, 0, new api.Slot())
}

spec.deleteColumn = function(param) {
  var self = this,
     idx = param.idx;

  var removed = self.columns.splice(idx, 1)[0];
  api.dispose(removed) // properly dispose of removed slot
}

// container structure 
if (data.columns.length > 0) {
   spec.columns.forEach(function(cV) {
      self.columns.push(new api.Slot({id: cV.id}))
   }
} else
   self.columns.push(new api.Slot())
```

#### template
```
<div data-bind="checked: _multi"><i class="icon-multi"></i><div>
<div data-bind="foreach: columns">
   <div data-bind="slot: $data"></div>
   <div data-bind="click: $parent.deleteColumn.bind($parent, {idx: $index})"><i class="icon-delete"></i></div>
   <div data-bind="click: $parent.addEmptyColumn.bind($parent, {idx: $index})"><i class="icon-plus"></i></div>
</div>
```