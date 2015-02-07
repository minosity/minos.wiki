## Topics

[[DataSource]]


# minOS Knockout Bindings

### embed
It is possible to embed a control or controls in your own control. What this means is you can use the view and viewmodel defined by another control to manipulate whatever model your own control supplies. For example, suppose you want a slider to toggle a property in your control's spec. You could implement your own slider, or you could embed the readily available Slider control and have it bound to the aforementioned property. This is easily done by the embed binding.

```    
<div data-bind="embed: {data: ..., spec: ..., ds: ...}"></div>
```

###### data
The object you want the embedded control to manipulate.
###### spec
The spec of the control to embed in JSON.
###### ds
The spec of the datasource that the control is using in JSON. This is optional.

##### Note 1
To retrieve the spec of the control you want to embed follow these steps or watch this video:   
1. Go to any form/page designer that can use the control to embed.  
2. Add the control to a box.  
3. Use the control's settings to configure the control to whatever you please. You can even have it use a datasource if supported.  
4. On the box's control panel, there is a 'get spec and ds' button. Click on it and you will see a JSON of the control's spec. If you had it use a datasource, a JSON of the datasource spec will also appear.  
5. Copy and paste the strings to the parameters of the embed binding.  

##### Note 2
The datasource, if using one, will only work if the control is in a context with the right permissions.