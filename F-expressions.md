# Django-like F-expressions

A very simple implementation of F-expressions (https://docs.djangoproject.com/en/5.2/ref/models/expressions/#f-expressions) has been implemented using the same named `F` class.
This allows referencing other attributes of an item dynamically, allowing you to update a counter in an atomic way for example.

Let's say you have a model with counter called `count`:

```python
    class YourModel(Model):
        a_pk = Field(str, pk=True)
        b_sk = Field(str, sk=True)
        count = Field(int)
```

Then updating the model can be done like:
```python
    object = YourModel(a_pk="primary_key", b_pk="secondary_key")
    object.update(count=F('count') + 1)
```
This will be one DynamoDB call, and will be executed atomically.
Currently only `add` is implemented.