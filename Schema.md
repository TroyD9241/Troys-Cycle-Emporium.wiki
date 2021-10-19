## Customer

|  Column Name  	| Data Type 	|                      Details                     	|
|:-------------:	|:---------:	|:------------------------------------------------:	|
|      _id      	|  Integer  	|                    Primary-Key                   	|
|      name     	|   String  	|                  Customer's name                 	|
|     email     	|   String  	|             Customer's email address             	|
|  phoneNumber  	|   String  	|              Customer's phone number             	|
|    createdAt          | Date          |             When the customer was created             |
| repairHistory         | Array         |             Customers repairs |
| bikes                 | Array         |            Customers bikes  |
## Repair

|       Column Name      	| Data Type 	|                  Details                  	|
|:----------------------:	|:---------:	|:-----------------------------------------:	|
|           _id          	|  Integer  	|                Primary-Key                	|
|      customerEmail     	|   String  	|          Customer's email: Index          	|
|        completed       	|  Boolean  	|      Has the reapair been completed?      	|
|   repairInstructions   	|   String  	|  A description of what needs to be done.  	|
| preferredContactMethod 	|   String  	| The best way to contact(Text, Phone, etc) 	|
|        inventoryItem        	|   Array  	| Shows the related customer's information. 	|
|          bike          	|   Array   	|          Shows the related bike.          	|
|        scheduledDate              |   Date        |  Shows when the customer was created          |

## Inventory

|   Column Name   	| Data Type 	|                    Details                   	|
|:---------------:	|:---------:	|:--------------------------------------------:	|
|     itemName    	|   String  	|           Used to identify the item          	|
| itemDescription 	|   String  	|     A description of the item, color..etc    	|
|     bicycle     	|  Boolean  	|           Categorize as a bicycle?           	|
|   accessories   	|  Boolean  	|          Categorize as an accessory?         	|
|      parts      	|  Boolean  	|             Categorize as parts?             	|
|   currentStock  	|  Integer  	|               Amount in stock.               	|
|      Owner      	|  Boolean  	|              Is the item owned?              	|
|    ownerEmail   	|   String  	| If it is owned..attach customer email: Index 	|