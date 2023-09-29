# Inputs that take anything

An *optional* input (but not a required one) can be specified with type '*'

```python
    @classmethod
    def INPUT_TYPES(s):
        return { "required" : {}, "optional" : { 'anything' : ( "*", {} ) } }

    def my_func(self, anything=None):
        # anything will be passed if the node is connected
```

You can connect any output to a * node, except that they don't play nicely with primitives or reroutes.