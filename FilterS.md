###  *exists

The filter will check if the field with the given path exists.

The path for this element can be given in 2 ways:
- Static path:

If the path is placed in the rule as the Element path this will be the final path that will be checked.

e.g. Filters.csv
```
#Tenant[0],ID[1],Type[2],Path[3],Values[4],ActivationInterval[5]
cgrates.org,FLTR_ACCOUNT_EXISTS,*exists,~*accounts.1001,,
```
- Dynamic path:

If the path is placed in the rule as the Values the path will be composed by replacing any dynamic paths with the value from the request.

The dynamic paths need to be specified between two semicolumns(`;`) characters. 

If you want to specify a dynamic prefix(e.g. `~*req`,`~*accounts`) that should be valid after the replacement of the dynamic value put a semicolumn(`;`) after the tilda(`~`).

e.g. Filters.csv
```
#Tenant[0],ID[1],Type[2],Path[3],Values[4],ActivationInterval[5]
cgrates.org,FLTR_ACCOUNT_EXISTS,*exists,,~;*accounts.;~*req.Account,
``` 