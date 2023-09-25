# First steps in extending the UI

## How to deploy JavaScript

Add a `js` folder to your repository, and in `__init__.py` include code along these lines:

```python
import os, shutil
import folder_paths

module_js_directory = os.path.join(os.path.dirname(os.path.realpath(__file__)), "js")
application_root_directory = os.path.dirname(folder_paths.__file__)
application_web_extensions_directory = os.path.join(application_root_directory, "web", "extensions", "A_UNIQUE_NAME")

shutil.copytree(module_js_directory, application_web_extensions_directory, dirs_exist_ok=True)

NODE_CLASS_MAPPINGS = {}
```

When ComfyUI loads your custom node, the `js` directory will be copied to [comfy]/web/extensions/A_UNIQUE_NAME, and all `.js` files in it will be sent to the browser and executed when the page is loaded.

## Making your node send a message

```python
class MyNode:
  IS_OUTPUT = True
...
  def the_func(self, input, ...):

    return { "ui": {"name":value}, "result" : (the output tuple) }
```
Only output nodes send a message back to the front end; the message is defined by replacing the usual tuple at the end of your function with a dictionary where the tuple is keyed to `result` and a message dictionary is keyed to `ui`.

## How to register an extension

You'll most likely want to write something like:
```JavaScript
import { app } from "../../../scripts/app.js";
app.registerExtension({                                                                       // 1
	name: "a.unqiue.name.for.this.extension",
	async beforeRegisterNodeDef(nodeType, nodeData, app) {                                // 2
		if (node?.comfyClass === "The unique name of my node class on the backend") { // 3
			const onExecuted = nodeType.prototype.onExecuted;                     // 4
			nodeType.prototype.onExecuted = function (message) {
				onExecuted?.apply(this, arguments);                           // 5
				// do something with the message                              // 6
			}
		}
	},
}),
```
Walking through that:
- 1 Using the ComfyUI app.js we're registering an extension by passing a unique name and an async function
- 2 The function name determines when it is called - see below
- 3 beforeRegisterNodeDef is called for every nodeType so check if it's your node
- 4 onExecuted is called when the node finishes executing. If there's already an onExecuted method, save it in the const
- 5 replace onExecuted with your new code; the first line of which calls the one you saved
- 6 message is that dictionary you defined in the python 'ui' return

