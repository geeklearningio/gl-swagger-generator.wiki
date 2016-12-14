Welcome to the gl-swagger-generator wiki!


How it works

input : swagger schema

swagger visitors : 
- customVisitors (extensibility point) ;
- detect definitions (both explicit and anonymous) and build operations
    --> users definition and operation filters (extensibility point);


generation context visitors

- type trimmer -> uses dependencies
- type mapper -> uses language provider

extensibility points


todo -> 
- generation context should keep track of underlying swagger schema objects.
- templates: fix indentation
