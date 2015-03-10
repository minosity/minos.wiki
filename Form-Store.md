<pre>
// fs = FormStore

<u>Access container</u>
var containers = fs.containers(containerId) // return observable array

<u>Functions</u>
fields
getIndex


<u>Subscribe to container change:</u>
var subscriber= fs.subscribeContainer(containerId, {
  'added': function (obj) {},
  // arguments[0] -> { status: 'added', index: 0, value: }
  'deleted': function () {},
  // arguments[0] -> { status: 'deleted', index: 0, value: }
  'change': function () {}
  // arguments[0] -> latest value for observable array
})


<u>Access field</u>
var fields = fs.containers(containerId)[containerIndex].fields(fieldId) // return observable array

<u>Subscribe to field change:</u>
var subscriber= fs.subscribeField(boxId, {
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