<pre>
<u>Subscribe to container change:</u>

var fs = new FormStore()
fs.watchRow(containerId, {
  'added': function (obj) {},
  // arguments[0] -> { status: 'added', index: 0, value: }
  'deleted': function () {},
  // arguments[0] -> { status: 'deleted', index: 0, value: }
  'change': function () {}
  // arguments[0] -> latest value for observable array
})

<u>Subscribe to container change:</u>

var fs = new FormStore()
fs.watchData(containerId, {
  'added': function (obj) {},
  // arguments[0] -> { status: 'added', index: 0, value: }
  'deleted': function () {},
  // arguments[0] -> { status: 'deleted', index: 0, value: }
  'change': function () {},
  // arguments[0] -> latest value for observable array
  'data': function () {}
  // arguments[0] -> { status: 'data', index: 0, value: , conIndex: 0 }
})
</pre>