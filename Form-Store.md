<pre>
Subscribe to container change:

var fs = new FormStore()
fs.watchRow(containerId, {
  'added': function (obj) {},
  // arguments[0] -> { status: 'added', index: 0, value: }
  'deleted': function () {},
  // arguments[0] -> { status: 'deleted', index: 0, value: }
  'change': function () {}
  // arguments[0] -> 
})

</pre>