## Annotations
ClassTransform has two types of annotations:
 - Annotations that are used to give information about the injection (e.g. `CInject`)
 - Annotations that are used to give hints to ClassTransform (e.g. `CTarget`)

### Injection annotations
| Annotation                                                 | Description                                                              |
| ---------------------------------------------------------- | ------------------------------------------------------------------------ |
| [CASM](annotations/injection/CASM)                         | Manually inject into a class/method using direct ASM                     |
| [CInject](annotations/injection/CInject)                   | Inject a method call into a method                                       |
| [CModifyConstant](annotations/injection/CModifyConstant)   | Modify a constant value in a method (e.g. `int`, `String`, `float`, ...) |
| [COverride](annotations/injection/COverride)               | Override a method in a class                                             |
| [CRecordComponent](annotations/injection/CRecordComponent) | Add a new field to a record class                                        |
| [CRedirect](annotations/injection/CRedirect)               | Redirect a method call/field access                                      |
| [CWrapCatch](annotations/injection/CWrapCatch)             | Wrap a try-catch around a method/method call                             |
| [CWrapCondition](annotations/injection/CWrapCondition)     | Wrap an if statement around a method call/field put                      |

### Hint annotations
| Annotation                                   | Description                                                                                                  |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| [CInline](annotations/CInline)               | Mark a method to be inlined by ClassTransform                                                                |
| [CLocalVariable](annotations/CLocalVariable) | Capture a local variable in a method and pass it to the transformer method (also allows modifying the value) |
| [CShadow](annotations/CShadow)               | Shadow a field/method in a transformer to make it accessible                                                 |
| [CShared](annotations/CShared)               | Share a field between multiple transformer methods inside the same target method                             |
| [CSlice](annotations/CSlice)                 | Specify a slice of a method for easier targeting of method calls and field accesses                          |
| [CTarget](annotations/CTarget)               | Specify a target for an injection annotation                                                                 |
| [CTransformer](annotations/CTransformer)     | Specify a target class for a transformer                                                                     |
| [CUpgrade](annotations/CUpgrade)             | Upgrade a class to a newer version (Only sets the version number, no actual upgrading)                       |
