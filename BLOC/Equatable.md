Equatable package - Flutter

Equatable package is used to create custom equality of objects. If two objects have IDs but other fields are different then technically they are different objects as per flutter's == definition. But we know that if IDs are same these objects are same. So, we alter the definition of == operator with equatable package.

We alter the property in every model we create. See: Any entities like Post, Publisher, etc for implementation details.