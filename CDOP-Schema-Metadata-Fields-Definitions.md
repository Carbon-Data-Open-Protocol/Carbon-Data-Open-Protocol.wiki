

<body link="#467886" vlink="#96607D">


metadata   field name | definition
-- | --
schema | The organization   responsible for the schema
pre   issuance inclusion | Designates whether a field is considered pre-issuance
field_id | The id for the generated   CDOP field
field_name | The field name in the schema. The name of the field is not provided in   a strict sense - it means that the name is formed in a natural language. We   leave the implementation details up to the participants, where they can   decide whether to apply "cammel case", underscore or any other   notation, to represent the name of any given field.
associated_entity | The table or object name in   the schema. An entity would contain a number of fields (at least one),   serving as an abstraction of a real-life concept. For instance: a project   would be an entity containing fields, describing the project attributes.
cardinality | 0..1 (zero or one values), 0..* (zero to many values), 1..* (one value   required, can be many), 1..1 (required, only one value).     In this context the cardinality relates to the field value (not to a   relation to any other entity). For instance, if a field is optional and can   contain a single value, like a number, it would be marked as   "0..1". In, on the other hand, case, where field could potentially   contain a list or a set of values and is considered mandatory, it would be   marked "1..*". In the event that fields are grouped together in a nested structure with the same field path, the cardinality options are binary - 1..1 (required) & 0..1 (optional). In both instances, however, multiple values can be recorded due to the nested structure of the arrays. 
datatype | Datatype of the field
required_optional | If the field is required or optional according to the schema
data_source | Where this data is coming   from (ex. project developer, registry, etc.)
Mutability | Whether a field is more static or more dynamic. A field being Mutable   indicates that anybody could change the response after its been entered   whereas immutable indicates that once a response has been tallied, it cannot   be updated unless a relevant process is followed, for instance: change of a   value of an immutable field would require proposal, review by all parties   (market players) and a decision of approval or rejection of the change.
public_private | If the field is public or   private. Public means that the value in a field can be shown to anybody   without restrictions. On the other hand, public doesn't mean that the data   can be used freely and may still be governed by legal terms or otherwise   restricted. Private means, that the value in a field is not visible to   anybody. The decision whether to reveal the data is made, for instance, by   the data owner or by a regulatory body.
definition | Definition given in the schema describing the field



</body>

</html>
