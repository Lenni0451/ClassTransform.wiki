The `CTransformer` annotation is used to mark the target class of a CTransformer.\
The target can be specified as a class or a string.

To specify the target as a class, use the `value` field of the annotation.
```java
@CTransformer(TestClass.class)
public class Transformer {
```

To specify the target as a string, use the `name` field.
```java
@CTransformer(name = "com.example.TestClass")
public class Transformer {
```
