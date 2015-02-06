# DataSource
The ds namespace holds all the datasource API functions.

### ds.ready([callback])
###### callback
This callback has no parameters. Before you can use any other functions, the datasource needs to ready itself. Once it is ready, the callback of the ready function will trigger. The callback is where you can use the other functions.

### ds.info()
###### Return
An object containing information about the datasource the control is currently consuming.

### ds.fields()
###### Return
An object containing all the fields of the datasource the control is currently consuming. The fields also includes those joined from other datasources.

# minOS Knockout Bindings

## embed
It is possible to embed a control or controls in your own control. What this means is you can use the view and viewmodel defined by another control to manipulate whatever model your own control supplies. For example, suppose you want a slider to toggle a property in your control's spec. You could implement your own slider, or you could embed the readily available Slider control and have it bound to the aforementioned property. This is easily done by the embed binding.

```    
<div data-bind="embed: [param]"></div>
```

###### param  
This is an object with three properties:
* data: The object you want the embedded control to manipulate (i.e. the model).
* spec: The spec of the control to embed (i.e. the view and viewmodel) in JSON.
* ds: The spec of the datasource that the control is using in JSON. This is optional.

##### Notes
To retrieve the spec of the control you want to embed follow these steps or watch this video:   
1. Go to any form/page designer that can use the control to embed.  
2. Add the control to a box.  
3. Use the control's settings to configure the control to whatever you please. You can even have it use a datasource if supported.  
4. On the box's control panel, there is a 'get spec and ds' button. Click on it and you will see a string of the control's spec. If you had it use a datasource, a string of the datasource spec will also appear.  
5. Copy and paste the strings to the parameters of the embed binding.  