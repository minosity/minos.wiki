## new _m.Slot({id: ...})

#### id
The id of fields (controls or containers) to load into the slot. If not provided, the slot is considered empty.

#### Return
Returns a slot, which holds containers or controls.

## _slot binding

Bind a slot to render the contents of the slot. If the slot is empty, then an 'Add Control/Container' button will appear for designers to add contents to the slot.

## Example: Columns in Core-Containers

#### Container spec
```
{
	"_id": "c2",
	"_multi": "false",
	"columns": [{"id": "c3"}, {"id": "f2"}, {"id": "f3"}, {"id": "c4"}]
}
```

#### Container class
```
function Container(param) {
   var self = this,
      spec = param.spec,
      root = param.root;

   // required by system
   self._id = ko.o('')
   self._multi = ko.o(false)

   // container structure
   self.columns = ko.o([])

   // container functions
   self.addEmptyColumn = self.addEmptyColumn.bind(self)
   self.deleteColumn = self.deleteColumn.bind(self)

   // initialize
   self.init(param)

}
Container.prototype = {
   init: function(param) {
      var self = this,
         spec = param.spec,
         root = param.root;

      // required by system
      self._id(spec._id || counter.next('c'))
      self._multi(spec._multi || false)

      // container structure 
      if (spec.columns.length > 0) {
         spec.columns.forEach(function(cV) {
            self.columns.push(new _m.Slot({
               id: cV.id
            }))
         })
      } else
         self.columns.push(new _m.Slot())
   },
   addEmptyColumn: function(param) {
      var self = this,
         idx = param.idx;

      self.columns.splice(idx, 0, new _m.Slot())
   },
   deleteColumn: function(param) {
      var self = this,
         idx = param.idx;

      self.columns.splice(idx, 1)
   }
}
```

#### Container template
```
<div data-bind="checked: _multi"><i class="icon-multi"></i><div>
<div data-bind="foreach: columns">
   <div data-bind="_slot: $data"></div>
   <div data-bind="click: $parent.deleteColumn.bind($parent, {idx: $index})"><i class="icon-delete"></i></div>
   <div data-bind="click: $parent.addEmptyColumn.bind($parent, {idx: $index})"><i class="icon-plus"></i></div>
</div>
```