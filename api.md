In your custom node python file...

```python
from server import PromptServer
from aiohttp import web

@routes.post('/a_new_path')
async def my_hander_method(request):
    post = await request.post()
    x = post.get("something")
    return web.json_response({})
```