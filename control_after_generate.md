# Control after generate

Seeds in the KSampler nodes are INT with an additional feature - the control_after_generate setting. This is automatically added to any INT with the name seed or noise_seed. If you want to apply it to another widget (for instance, variation_seed...), here's the code I used in the variation noise nodes:

```javascript
import { app } from "../../../scripts/app.js";
import { addValueControlWidget } from "../../../scripts/widgets.js";

app.registerExtension({
	name: "my.unique.extension.name",
	async nodeCreated(node) { 
        const variationSeedWidgetIndex = node.widgets?.findIndex((w) => w.name === 'variation_seed'); 
        if (variationSeedWidgetIndex > -1) {
            const variationSeedWidget = node.widgets[variationSeedWidgetIndex];
            const variationSeedValueControl = addValueControlWidget(node, variationSeedWidget, "fixed");
            node.widgets.splice(variationSeedWidgetIndex+1,0,node.widgets.pop());
        }
    }
});
```

nodeCreated is called for every node type; search the node widgets for ones called variation_seed, use the addValueControlWidget method to add the control to the end of the widget list, and then use splice to move it to directly after the variation_seed.