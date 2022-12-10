# Welcome to the SoftwareEngineering4110 wiki!

## WSU INC. Wholesale Food Distribution

WSU INC. Wholesale Food Distribution (WFD) is a wholesale food distribution app that manages the supply of food and transfer of funds between user profiles of both customers and vendors. To learn how to install the application click on <a href="https://github.com/CrazyOp145/SoftwareEngineering4110/blob/main/installation.md">installation.md</a>

### Login and Logout
* Login validation will check the login of the User ID and Password.
* Login validation will return the User Role of the User to restrict access to specific functions.
* Users are able to log out from the application from the Main Menu.

### User Profiles
* Owner Users are able to create user accounts, item profiles, and customer profiles.
* Users are able to search, delete, and update specific profiles based on the user role.

### <a href="https://github.com/CrazyOp145/SoftwareEngineering4110/blob/main/src/Profiles/Items/README">Item Profiles</a>
* After the user signs in, the system will determine the role of the user and give them certain abilities depending on the type of their role. 
* The purchaser users; owner users; inventory manager users shall allow creating item profiles. 
* The purchaser users; owner users shall allow updating any items.
* The purchaser users; owner users shall allow search items by its id; name or expiration date. 
* The purchaser users; owner users; inventory manager users shall allow deleting any items.
* All users shall able to see a list of items in the system.

### <a href="https://github.com/CrazyOp145/SoftwareEngineering4110/blob/main/src/Profiles/PurchaseOrder/README">Purchase Order</a>
* The purchaser users shall allow creating a purchase order.
* The purchaser users shall allow searching for existing purchase order.

### Customer Profiles
* When an owner user Logs In to the application they are able to create a customer profile.
* The owner user is also able to search for any currently existing Customer Profile.
* The owner user has the ability to delete a customer profile if they desire, although they will be warned that it will delete all associated invoices as well
* The owner user has the ability to view a full list of the current customer profiles by going into the search customer profiles page.
* The owner user has the ability to select a customer profile and edit all of the details of a customer profile except for the ID.

### Customer Orders
* When a salesperson logs in to the application it will allow them to create a customer order.
* They will be able to select items from a list of items as well as selecting what customer the order will be linked to. 

## UML Diagrams
### Item Factory UML
[[https://github.com/CrazyOp145/SoftwareEngineering4110/blob/main/ImagesForWiki/ItemFactoryUML.png]]
### User Profile Factory UML
[[https://github.com/CrazyOp145/SoftwareEngineering4110/blob/main/ImagesForWiki/UserProfileFactoryUML.png]]

## Efforts Breakdown

| Members | Mahz Alam | Paulo Burgess | Shijie Du | David Her |
| --- | --- | --- | --- | --- |
| Code Design | 25% | 30% | 35% | 25% |
| Wiki Design | 25% | 25% | 20% | 35% |
| Code Research | 25% | 25% | 25% | 10% |
| Debugging | 25% | 30% | 20% | 30% |
| Total | 100% | 100% | 100% | 100% |


## Sprints
* <a href="https://github.com/CrazyOp145/SoftwareEngineering4110/wiki/Sprint-%231"> Sprint #1 </a>
* <a href="https://github.com/CrazyOp145/SoftwareEngineering4110/wiki/Sprint-%232"> Sprint #2 </a>
* <a href="https://github.com/CrazyOp145/SoftwareEngineering4110/wiki/Sprint-%233"> Sprint #3 </a>