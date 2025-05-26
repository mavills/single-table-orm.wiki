Models represent types of objects you can store in DynamoDB.
It is best explained using examples.

| PK                      | SK        | GSI1PK | tenant_name | integration_id | locked | last_seen_run | enabled | notebook_path                | created_on | static_files | dynamic_files |
|-------------------------|-----------|--------|--------------|----------------|--------|----------------|---------|------------------------------|-------------|---------------|----------------|
| T#tenant-2#Integrations | I#INT0001 |        | crusty-crab-tenant   | INT0001        | TRUE   | run_21901      | TRUE    | s3://buckentname/notebooks/...     | 17000000    | [...]         | [...]          |

In this example, we represent an integration for a specific tenant. The integration has a tenant name and integration, which define the PK and SK.

The PK is constructed from taking all class attribute names marked as PK, concatinating them, and applying the suffix. Here are some examples:
```python
class Fruit:
  apple = Field(str, pk=True)
  banana = Field(str, pk=True)
  coconut = Field(str, pk=True)
  date = Field(str)

>>> A().get_pk()
... A#<value_of_apple>#B#<value_of_banana>#C#<value_of_coconut>#Fruit
```
As you can see, the class name is added as suffix. You can change this suffix using the meta class:
