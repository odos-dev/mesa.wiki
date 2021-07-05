# Nodes
## Person
* name
* fullname
* birth
* gender
* email
* phone

**Constrains**
```python
CREATE [BTREE] INDEX [person_index] [IF NOT EXISTS] FOR (n:Person) ON (n.name)
CREATE CONSTRAINT [unique_person] [IF NOT EXISTS] ON (n:Person) ASSERT n.name IS UNIQUE
#birth is timestamp
# NOT NULL CONSTRAINT HAVE TO BE ON BUSINNESS FACADE, BECAUSE IT IS ONLY SUPORTED IN ENTERPRISE EDITION
CREATE CONSTRAINT [person_notnull] [IF NOT EXISTS] ON (n:Person) ASSERT n.name IS NOT NULL
CREATE CONSTRAINT [person_notnull] [IF NOT EXISTS] ON (n:Person) ASSERT n.email IS NOT NULL
CREATE CONSTRAINT [person_notnull] [IF NOT EXISTS] ON (n:Person) ASSERT n.phone IS NOT NULL




# Relationships
