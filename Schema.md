## Customer

|  Column Name  	| Data Type 	|                      Details                     	|
|:-------------:	|:---------:	|:------------------------------------------------:	|
|      _id      	|  Integer  	|                    Primary-Key                   	|
|      name     	|   String  	|                  Customer's name                 	|
|     email     	|   String  	|             Customer's email address             	|
|  phoneNumber  	|   String  	|              Customer's phone number             	|
| repairHistory 	|   Array   	| Collection of the customer's repair appointments 	|

## Repair

|       Column Name      	| Data Type 	|                  Details                  	|
|:----------------------:	|:---------:	|:-----------------------------------------:	|
|           _id          	|  Integer  	|                Primary-Key                	|
|      customerEmail     	|   String  	|          Customer's email: Index          	|
|        completed       	|  Boolean  	|      Has the reapair been completed?      	|
|   repairInstructions   	|   String  	|  A description of what needs to be done.  	|
| preferredContactMethod 	|   String  	| The best way to contact(Text, Phone, etc) 	|
|        customer        	|   Object  	| Shows the related customer's information. 	|
|          bike          	|  Object   	|          Shows the related bike.          	|

## Invetory

|       Column Name      	| Data Type 	|                  Details                  	|
|:----------------------:	|:---------:	|:-----------------------------------------:	|
|           _id          	|  Integer  	|                Primary-Key                	|
|      customerEmail     	|   String  	|          Customer's email: Index          	|
|        completed       	|  Boolean  	|      Has the reapair been completed?      	|
|   repairInstructions   	|   String  	|  A description of what needs to be done.  	|
| preferredContactMethod 	|   String  	| The best way to contact(Text, Phone, etc) 	|
|        customer        	|   Object  	| Shows the related customer's information. 	|
|          bike          	|  Object   	|          Shows the related bike.          	|