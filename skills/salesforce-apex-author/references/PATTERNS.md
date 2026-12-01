# Apex patterns (quick reference)

## Role suffixes

| Suffix | Responsibility |
|--------|----------------|
| `Service` | Business logic |
| `Handler` | Trigger orchestration |
| `Selector` | Queries |
| `Controller` | UI / AuraEnabled entry |
| `Batch` | Batchable jobs |
| `Queueable` | Queueable jobs |
| `Scheduler` | Schedulable entry |
| `Test` | Test class for the type under test |

## Selector sketch

```apex
public with sharing class AccountSelector {
    public static List<Account> byIds(Set<Id> ids) {
        return [
            SELECT Id, Name, Customer_Tier__c
            FROM Account
            WHERE Id IN :ids
            WITH USER_MODE
        ];
    }
}
```

## Handler sketch

```apex
public with sharing class AccountTriggerHandler {
    public static void handle(
        List<Account> newList,
        Map<Id, Account> oldMap,
        System.TriggerOperation operation
    ) {
        switch on operation {
            when BEFORE_INSERT, BEFORE_UPDATE {
                AccountService.applyCustomerTier(newList);
            }
            when else {
                // no-op or route other events
            }
        }
    }
}
```

## Test sketch

```apex
@isTest
private class AccountServiceTest {
    @isTest
    static void applyCustomerTier_setsTier() {
        Account a = new Account(Name = 'Test');
        insert a;

        Test.startTest();
        AccountService.applyCustomerTier(new List<Account>{ a });
        Test.stopTest();

        Account result = [SELECT Customer_Tier__c FROM Account WHERE Id = :a.Id];
        Assert.isNotNull(result.Customer_Tier__c, 'Tier should be set');
    }
}
```
