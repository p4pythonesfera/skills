# Common SFDX source paths

| Metadata | Typical path |
|----------|----------------|
| Apex class | `force-app/main/default/classes/MyClass.cls` (+ `.cls-meta.xml`) |
| Apex trigger | `force-app/main/default/triggers/MyTrigger.trigger` (+ `.trigger-meta.xml`) |
| LWC | `force-app/main/default/lwc/myComponent/` |
| Flow | `force-app/main/default/flows/Object_Purpose.flow-meta.xml` |
| Custom field | `force-app/main/default/objects/Account/fields/My_Field__c.field-meta.xml` |
| Validation rule | `force-app/main/default/objects/Account/validationRules/Rule_Name.validationRule-meta.xml` |
| Permission set | `force-app/main/default/permissionsets/Purpose_Name.permissionset-meta.xml` |

Prefer editing existing files when the change extends current metadata rather than creating near-duplicates.
