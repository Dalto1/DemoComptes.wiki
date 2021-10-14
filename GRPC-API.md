# Commandes
## Accounts
|                             	| Input                 	| Output                	|
|-----------------------------	|-----------------------	|-----------------------	|
| AccountCreate               	| AccountCreateParams   	| AccountCreateResponse     	|
| AccountGetAll                 | google.protobuf.Empty 	| AccountGetAllResponse     	|
| AccountDeleteAll            	| google.protobuf.Empty 	|  AccountDeleteAllResponse	|
| AccountFindByAccountId               | AccountFindByAccountIdParams   	| AccountFindByAccountIdResponse     	|
| AccountUpdate               	| AccountUpdateParams    	| AccountUpdateResponse     	|
| AccountDeleteByAccountId             | AccountDeleteByAccountIdParams    	| AccountDeleteByAccountIdResponse 	|
| GetTransactionsByAccountId    	|   GetTransactionsByAccountIdParams  	| GetTransactionsByAccountIdResponse     	|
| DeleteAllTransactionsByAccountId	| DeleteAllTransactionsByAccountIdParams    	| DeleteAllTransactionsByAccountIdResponse 	|

## Transactions
|                      	| Input                  	| Output                	|
|----------------------	|------------------------	|-----------------------	|
| TransactionCreate    	| TransactionCreateParams  	| TransactionCreateResponse 	|
| TransactionGetAll      	| google.protobuf.Empty  	| TransactionGetAllResponse 	|
| TransactionDeleteAll 	| google.protobuf.Empty  	| TransactionDeleteAllResponse 	|
| TransactionFindByTransactionId      	| TransactionFindByTransactionIdParams 	|  TransactionFindByTransactionIdResponse	|
| TransactionUpdate    	| TransactionUpdateParams  	| TransactionUpdateResponse 	|
| TransactionDeleteByTransactionId    	| TransactionDeleteByTransactionIdParams 	| TransactionDeleteByTransactionIdResponse 	|