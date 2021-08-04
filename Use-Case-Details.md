# Use Case details

## Title1: Registration
### Actor: Customer, Provider, system
### Scenario:

* Users need to sign up first with personal email and password.

* Users get email and password confirmation.

* After signing up, users need to log with that personal email and password.

* Users can view the login page.

### Exception:

* Too many server requests are not controllable for the server.

* Too much user at a same time can cause server traffic.

* Handling too many users requests at the same time can slow down server.

* User Input error.

* Incorrect password

### Precondition:

* Users have devices that support internet service.

* Users have internet connection.

* Users are familiar with web browsing and can interact with website.

### Post-condition:
* **Successful:** Users can register or sign-up

* **Unsuccessful:** Due to server error or heavy traffic, users can’t open the web page after signing up.

* **Unsuccessful:** Because of putting invalid user name, users might not get access to the web page.

### Exception: Stay in the same page if possible.

## Title2: Search desired dress
### Actor: User
### Scenario:

* User have to put the dress type or category name to search for the searched dress.

* User can also search by dress name.

* User can see the description of the dress.

* User can view the dress price.

### Exception:

* Too many server request is not controllable for the server.

* Too much user at a same time can cause server traffic. Mostly, sales season.

* User Input error.

### Precondition:

* Users have devices that support internet service.

* Users have to logged into the system for search dress.

* Users are familiar with web browsing and can interact with website.

* Users have internet connection.

* Users have to register on the system.

### Post-condition:

* Successful: User can search dress successfully.
* Unsuccessful: Due to server problem and dress stock-out  users can’t find the dress. Users can see an error message and system are asking for try again.
* Exception : Stay in the same page if possible.

## Title3: Login
### Actor: Customers
### Scenario:

* Customers can view the login page.

* Customers can view the login page to continue the order process.

* Hospitals can view the login to add products on cart.

### Exception:

* Handling unregistered users & redirecting them to register page.

### Precondition:

* Users have to register first to login.

* Users have devices that support internet service.

* Users have internet connection.

* Users are familiar with web browsing and can interact with website.

### Post-condition:

* Successful: Users can log in
* Unsuccessful: Due to server error or heavy traffic, users can’t open the web page after signing up or getting logged in.
* Unsuccessful: Because of putting wrong password, users might not get access to the web page.
Exception: Stay in the same page if possible.

## Title4: Cart

### Actor: User(Admin,Customer)

### Scenario:

* Customer can see his/her cart  list.

* From cart list user can move forward to order the product.

* User can see all the order related information from cart.

* User Input error.

### Exception:

* Too much user at a same time can cause server traffic.

* User Input error.


### Precondition:

* Users have devices that support internet service.

* Users have internet connection.

* Users are familiar with web browsing and can interact with website.

* User has register on the system.

* Users have to logged into the system.

### Post-condition:

* Successful: User can get information successfully.

* Unsuccessful: Due to server problem user can’t request. User can see an error message and system are asking for try again.

### Exception: 

* Stay in the same page if possible.

## Title5: Payment

### Actor: Admin, Customer

### Scenario:

* Admin can view all order request according to customers need.

* User can accept order request.

* Then they can contact with their clients for completing payment.

### Exception:

* Too many server request is not controllable for the server.

* Too much user at a same time can cause server traffic.

### Precondition:

* Users have to register to the system.

* Users have to log into their account to receive the request.

* Users have to accept the request, able to contact to the provider.

### Post-condition:

* Successful: Admin can get the order request and provide it successfully.

* Unsuccessful: Admin can’t get the request for server problem . User can see an error message and ask to try again.

* Exception : Stay in the same page if possible.

## Title6: Product Category 
### Actor: Customer
### Scenario:
* Customer can find dress based on the category

* From category user can get the details of the dress

* User Input error.

### Exception:

* Too many users at the same time can cause server traffic.

* User Input error.

### Precondition:

* Users have devices that support internet service.

* Users have an internet connection.

* Users are familiar with web browsing and can interact with websites.



### Post-condition:
* Successful: Users can get information successfully.

* Unsuccessful: Due to server problems, users can’t request. Users can see an error message and the system is asking to try again.

* Exception: Stay on the same page if possible.
