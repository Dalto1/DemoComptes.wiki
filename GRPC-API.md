# Commandes
## Accounts
|                             	| Input                 	| Output                	|
|-----------------------------	|-----------------------	|-----------------------	|
| AccountCreate               	| ProtoAccountModel     	| ProtoAccountModel     	|
| AccountList                 	| google.protobuf.Empty 	| ProtoAccountModel     	|
| AccountDeleteAll            	| google.protobuf.Empty 	| google.protobuf.Empty 	|
| AccountFind                 	| ProtoAccountNumber    	| ProtoAccountModel     	|
| AccountUpdate               	| ProtoAccountModel     	| ProtoAccountModel     	|
| AccountDelete               	| ProtoAccountNumber    	| google.protobuf.Empty 	|
| GetTransactionsByAccount    	| ProtoAccountNumber    	| ProtoAccountModel     	|
| DeleteTransactionsByAccount 	| ProtoAccountNumber    	| google.protobuf.Empty 	|

## Transactions
|                      	| Input                  	| Output                	|
|----------------------	|------------------------	|-----------------------	|
| TransactionCreate    	| ProtoTransactionModel  	| ProtoTransactionModel 	|
| TransactionList      	| google.protobuf.Empty  	| ProtoTransactionModel 	|
| TransactionDeleteAll 	| google.protobuf.Empty  	| google.protobuf.Empty 	|
| TransactionFind      	| ProtoTransactionNumber 	| ProtoTransactionModel 	|
| TransactionUpdate    	| ProtoTransactionModel  	| ProtoTransactionModel 	|
| TransactionDelete    	| ProtoTransactionNumber 	| google.protobuf.Empty 	|