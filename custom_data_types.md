# Can I create my own data types?

If you just want to pass python objects between two custom nodes, you don't have to do anything complicated. Just pick a (unique) string (say, CHEESE), and use it to describe the RETURN_TYPE and INPUT_TYPE. ComfyUI (both in the python backend, execution.py, and the JavaScript front end) just checks that the string is the same - so you'll be able to connect the nodes together, and your python object will be passed through.

---

If you want a widget that creates the new data type, that's a bit more involved. Here's what Lerc wrote...

On the JavaScript side, data types are represented by widgets in the node editor. 

A node plugin can provide a method getCustomWidgets to declare the type CHEESE

```javascript
  getCustomWidgets(app) {
    return {
      CHEESE(node,inputName,inputData,app) {
         const widget = /* Make A Custom Widget To Edit Cheese */
          node.addCustomWidget(widget);
         return  widget;
      } 
    }
  },
```

This code requires a bit of attention to follow. getCustomWidgets returns an object. That object contains the field CHEESE which has a function for a value. That function creates a node widget for handling the data type and is called when a node has an INPUT_TYPE declared of type CHEESE

```python
    "required": {
                "slice": ("CHEESE",),     
```

A custom widget is of the form

```javascript
const widget = {
type: inputData[0],
name,
size: [128,128],
_value : "",
get value() {
return this._value
},
set value(newValue) {
this._value=newValue
},
draw(ctx, node, width, y) {
},
computeSize(...args) {
return [128,128];
},
async serializeValue(nodeId,widgetIndex) {
return "Data That Goes to the Python Side";
}
}
```

There are probably more fields and methods available, but these are what I have used for making my own widgets so far. That canvas context that you are given seems to be for the entire node so you can draw wherever you want, not just in the widget area.

Looking at [litegraph.js](https://github.com/jagenjo/litegraph.js) will give you more info on node widgets.