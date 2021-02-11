# Objects or variables inside template

Template dict inside template_data of config.toml are also loaded.

## entry

```python
class Entry:
    title: str
    link: str
    description: str
    author: str
    published: Optional[str]
    time: Optional[datetime]
    safe_title: str
    safe_description: str
```

## channel

```python
class Channel:
    title: str
    link: str
    description: str
    safe_title: str
    safe_description: str
```