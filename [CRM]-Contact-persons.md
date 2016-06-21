However contact persons integrated with debtor data. Sometimes you want only te add, update or remove separate contact persons behind a debtor.

## show() & list()   
You can use the [debtor show() function](https://github.com/mainpixel/laravel-api/wiki/%5BCRM%5D-Contact-persons) to list all contact persons.  

## edit() 
```php
use Mainpixel\Api\Types\Crm\Contacts;  

public function edit($id,Contacts $debtors){  
    $debtorData = $debtors->edit([
        'identifier' => $id,
        'data' => request()->all(),
    ]);  
    return response->json([...]);
}
```
| Variable      | Function      |
| ------------- |:-------------:|
| identifier    | Unique debtorID.  |
| data    | POST data from your form.  |

> You can get an unique identifier by using the list option.  