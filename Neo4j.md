## Table of Contents
#### [Graph](https://github.com/odos-dev/mesa/wiki/Neo4j#graph-schema)
#### [Nodes](https://github.com/odos-dev/mesa/wiki/Nodes#nodes)
* [Person](https://github.com/odos-dev/mesa/wiki/Nodes#bust_in_silhouette---person)
* [Teams](https://github.com/odos-dev/mesa/wiki/Nodes#basketball--teams)

# Graph Schema
![Mosaico_db - rodrigofreitas.com](https://github.com/odos-dev/mesa/blob/main/Mosaico_db.png?raw=true)

# Nodes

## :bust_in_silhouette:   Person
**Properties**<br />
| :key: name<sup>*</sup><sup>U</sup> | fullname | birth | gender | email<sup>*</sup><sup>U</sup>  | phone<sup>*</sup>  |
|-|-|-|-|-|-|

**Constraints**
```python
#birth is timestamp
# NOT NULL CONSTRAINT HAVE TO BE ON BUSINNESS FACADE, BECAUSE IT IS ONLY SUPORTED IN ENTERPRISE EDITION
CREATE [BTREE] INDEX [person_index] [IF NOT EXISTS] FOR (n:Person) ON (n.name)
CREATE CONSTRAINT [unique_person] [IF NOT EXISTS] ON (n:Person) ASSERT n.name IS UNIQUE
```

## :basketball:  Teams
**Properties**<br />
| :key: name<sup>*</sup><sup>U</sup> | 
|-|

**Constraints**
```python
CREATE [BTREE] INDEX [team_index] [IF NOT EXISTS] FOR (t:Team) ON (t.name)
CREATE CONSTRAINT [unique_team] [IF NOT EXISTS] ON (t:Person) ASSERT t.name IS UNIQUE
```
# Relationships


## Notation
|:key:|<sup>*</sup>|<sup>U</sup>|
|-|-|-|
|index|Not Null|Unique|
