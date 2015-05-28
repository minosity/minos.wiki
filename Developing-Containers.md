## con.slot(id)

#### id
The id of the container, widget or field to return. If no id is given, returns null.

#### Return
A container, widget, field or null.

## slot binding

Bind a container, widget or field to render it. If binding to null, then an 'Add Field/Widget/Container' button will appear.

## Example: Columns in Core-Containers

#### data
```
{
  "columns": ["c3", "f2", "f3", "c4"]
}
```

#### init data
```
var con = require('container-api')

spec.columns = ko.o([])

spec.addEmptyColumn = function(idx) {
  spec.columns.splice(idx, 0, con.slot())
}

spec.deleteColumn = function(idx) {
  this.columns.splice(idx, 1)[0];
}

// container structure 
if (data.columns.length > 0) {
   spec.columns.forEach(function(cV){
      self.columns.push(con.slot(cV))
   })
} else
   self.columns.push(con.slot())

```

#### template
```
<div data-bind="foreach: columns">
   <div data-bind="slot: $data"></div>
   <div data-bind="click: $parent.deleteColumn.bind($parent, $index)"><i class="icon-delete"></i></div>
   <div data-bind="click: $parent.addEmptyColumn.bind($parent, $index)"><i class="icon-plus"></i></div>
</div>
```