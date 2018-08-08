## Code formatting
[YAPF](https://github.com/google/yapf) for better PEP8-compliant formatting

[isort](https://readthedocs.org/projects/isort/) to sort imports in correct order

```bash
yapf -vv -ir .
isort -y
```

## Random bits
### Create empty object
This works and is useful for development:
```
self = type('', (), {})()
self.status = 'wip'
```
> IG: WTF was I trying to do???
