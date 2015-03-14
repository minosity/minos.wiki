Field/Widget
<pre>
;(function (exports) {
  // this process can be call more then one time, 
  // use extend to prevent overwrite whole control object

  // attribute
  exports = _m.extend(exports, { 
    id: , // shortId
    name: , 
    type: , // 
    kind: , // w or f
    icon: ,
    cond: { // condition
      tmpl: {},
      fn: {}
    },
/**** if design mode ****/
    help: ,
    _cuid: , // creator user Id
    _uuid: , // last update user Id
    _uts: , // last create or update time stamp 
/**** end if ****/
  };

  // script and function
  (function (exports) {
    //** Common Script **//
    
    //** Design Script **//

    //** Runtime Script **//

    exports.init = function (spec, data, ds) {
      data = data || {};
      
      spec.noJSON = ['NoMulti', 'NoReq', 'NoUniq', ...]
    }
/**** if field ****/
    exports.initData = function (spec, data) {}
/**** end if ****/
  })(exports);

  // condition function
  (function (cond) {
  })(exports.cond);
})(_m.controls[controlId]);
</pre>