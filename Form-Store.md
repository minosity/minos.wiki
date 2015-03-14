# Container
<pre>
var containers = fs.containers(containerId) // return observable array

containers.addRow = function (index) // push will be apply if index is not a numeric, return new row
containers.removeRow = function (param) // param can be index number or data, return removed row in array

var container = containers()[0]

containers.fields = function (fieldId) // return observable array
container.index = function () // return index of current container in containers
container.multi = {
  fieldId1: false, fieldId2: true
}
</pre>
# Field
<pre>
var fields = container.fields(fieldId) // return observable array

fields.addData = function (newData) // return Data after field's Init
fields.removeData = // not yet finalize
fields.index = function () // return index of field's container in containers
fields.getBoxInstance = function (boxIndex) // if pass in boxIndex, return box instance, else return array of box instance
</pre>

# Subscribe the change:</u>
<pre>
<u>Containers:</u>
var subscriber = fs.subscribeContainer(containerId, {
  'added': function () {},
  // arguments[0] -> { status: 'added', index: 0, value: }
  'deleted': function () {},
  // arguments[0] -> { status: 'deleted', index: 0, value: }
  'change': function () {}
  // arguments[0] -> latest value for observable array
})

<u>Fields:</u>
var subscriber = fs.subscribeField(boxId, {
  'added': function (obj) {},
  // arguments[0] -> { status: 'added', index: 0, value: }
  'deleted': function () {},
  // arguments[0] -> { status: 'deleted', index: 0, value: }
  'change': function () {},
  // arguments[0] -> latest value for observable array
  'data': function () {}
  // arguments[0] -> { status: 'data', index: 0, conIndex: 0, value: }
})

<u>Dispose subscriber</u>
subscriber.dispose()
</pre>