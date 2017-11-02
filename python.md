### Create empty object
This works and is useful for development:
```
self = type('', (), {})()
self.status = 'wip'
```