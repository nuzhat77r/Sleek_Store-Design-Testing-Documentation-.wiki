# Software Requirements Specification 
# for 
# Online Clothing Store
 Team Members
 Nuzhat Raisa-181352642
 Nafisa Salsabil Zaman-1811202042
 Tanvirul Hassan-182949642
 
 North South University
 Software Engineering (CSE - 327)
 7th July 2021

# Contents
1 Introduction 1
 1.1 Purpose . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1
 1.2 Intended Audience . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1
 1.3 Intended Use . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1/2
 1.4 Product Scope . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
 1.5 Risk Definition . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
2 Overall Description 3 
 2.1 User Classes and Characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .3
 2.2 User Needs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3/4
 2.3 Operating Environment . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
 2.4 Constraints . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
 2.5 Assumptions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5
3 Requirements 6 
 3.1 Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . (6-9)
 3.2 Non Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 9/10
 
 
 
 
 
# Chapter 1……………………………………………………………….1 
# Introduction
## 1.1 Purpose
Online Clothing Store system is based on the concept of shopping online during this pandemic 
situation. The purpose of this system is basically to connect the providers and customers in a 
large platform where providers can increase their sales so fast and customers can buy their 
desired product from home which will also consume less time and make their life easier. On a 
web-based online store, it turns provides a greater opportunity for increased sales. Besides, 
customers also want many options before buying any product and want to order from home. So 
eventually, providers can reach a bigger number of customers and customers can reach a big 
number of clothing items from a single brand as well through this platform instantly from 
anywhere.
 
## 1.2 Intended Audience
Our intended Audience is: 
 Admin
 Customers
 Developers
## 1.3 Intended Use
This website is intended for customers who are willing to buy products online, want many 
alternatives from single and their favourite brand and want to save their time as well. Also for 
the owner of a clothing brand and who is willing to increase their sales or gain more market 
exposure. The rest of the SRS contains every detail required for the software to work 
effectively.
• Developers:
Developers can use this SRS to easily understand what’s the project about, which part they 
should focus more, which part to improve.…………………………………………………………………………..................................2
• Project Testers:
Testers can use this SRS to test the software as per requirements. This will make the testing 
more organised as from SRS testers can easily get the idea .
• Marketing Department:
Marketing department can use this SRS to get an idea about what they are going to promote .
## 1.4 Product Scope
Online Clothing Store is a single platform for single clothing brand to enhance their sales. This 
clothing brand will offer their products. In this application the customer can login, select 
products, quantity and proceed towards confirming order. After confirming the order, the 
clothing brand admin will get a notification of order and he will start dispatching the orders to 
the customer location with the required parcel. Payment method will be cash on delivery and 
online delivery both. This website will give the companies a greater exposure to their products.
Benefits of this web store:
1. User can order desired dress in home.
2. User can take time to think and choose. And user compare the product and price with other 
stores
3. User can get their products on time.
4. User can save their time, travel cost 
5. User can put a request to restock the product
6. User can get a safe shopping from home in this COVID season
7. User can celebrate Eid, Puja by using this site for shopping
8. User can send gifts to family, friends and relatives
## 1.5 Risk Definitions
System use must not cause any harm to human users.
# Chapter 2……………………………………………………………….........................3
# Overall Description
We are going to build a web based application that will be based on a online ecommerce site 
which is basically a online clothing store. In this COVID-19 situation people can easily buy their 
necessary clothing items on Eid, Puja or for daily use. Online shopping has the maximum level 
of safeguard rather going shopping mall for shopping. By this website, users can search their 
desirable items by searching option and they can make their payment online through bkash or 
banking cards
## 2.1 User Classes and Characteristics
There will be two types of users in the system. There are Admins/Shop owners and the 
customers. First of all, the admin or the shop owner control unit will have control and knowledge 
over the entire system. They can directly monitor the customer’s tasks and also can approve 
requests and products. They can add and remove products as well.The shop owner/admin will be 
able to see the shop's current order request and can accept and cancel the request and also, they 
can see all order done information. Along with ordering clothing stuff online, the customers can 
view their personal information and update it in need. They can view which orders are pending 
and which are received.
## 2.2 User Needs
We are basically building this system in order to help people do online shopping without needing 
to go out for shopping in this corona pandemic which is going to be fast and affordable. In the 
recent time in online shopping systems it takes a lot of time delivering the order to the customer 
as a certain delivery man goes to the shop then buy stuff and then finally deliver it which seems 
like a long process and requires quite a lot of time. Besides it is not safe in this COVID situation.
Therefore, we have built a fast and affordable portable online shopping system where a vehicle 
with clothing will be there in all over the country. By which the customers can get their ordered 
items faster than ever as the vehicle which is like a shop itself will reach the spot directly. Well 
first of all, Customers should need the information before they consume anything from the 
system. Our Web-application shall contain detailed information about the product, price, 
availability, physical shop Address. …………………………………………………………………………..................................4
Searching item: User can search item by their needs and can get info about that product. 
Customer Registration: To order something customer needs to register first. Name, id, address, 
phone number will be saved on DBMS.
 Update Info/Delete Info: Customer can update/delete his/her info
Login-Customer: After registration, user needs to login with personal email id, password. 
 Logout: Customer can log out
Change Password: Customer/User can change or reset their password.
Cart: Products can add to cart or can be removed from cart.
Give Orders & Payment: With product list, customer can give Order. Selected items from cart 
will be ordered.
 Order received: Till now received order of that customer will be shown.
 Order running: Till now running order will be shown once the order has done then 
automatically the order will be shift on received order.
## 2.3 Operating Environment
Operating environment for the online clothing store is listed below:
 • Distributed database: MySQL.
 • Operating system: Windows/ Linux/ MAC.
 • Back-end: Python, Django Framework
 • Front-end: HTML, CSS, JavaScript.
## 2.4 Constraints:
 A computer or a smart phone device will be needed to access the site.
 We have to develop the application in Python language.
 Client’s OS environment must be windows as the developed system works on windows.
 We have to finish our project within 8 weeks.…………………………………………………………………………..................................5
## 2.5 Assumptions
As it’s an online clothing store, it will be a web based platform, so 
 A good internet connection will be required to access the website.It will be assumed 
that the users will possess good internet connectivity. (web browsing and can interact 
with website.)
 Also, it is assumed that the user is familiar with the usage of smartphone as smart 
phone access will be needed. 
 Users will have to register using email address, so it is assumed that the will have one. 
 The user interface will be in Basic English, so it is assumed that the user will have basic 
knowledge of English.
# Chapter 3………………………………………………………………..............................6
## 3.1 Functional Requirements (User Story)
We will have 6 main features in our project. Each member will implement 2 features. 
There will be some sub-features under the main features. These features are going to 
described as “User Story” format.
### 3.1.1-
As a user I am a Customer or an admin 
I want to do the registration on this website 
So that, I can buy cloths through this website or access the ordering process. 
Confirmation/Acceptance:
There should be a few confirmation or pop up notification in the page.
 Shop owner (Admin) and customer will provide the first name, last name, email address, 
user name re-type password and password. Admin/ customer will get a confirmation 
mail. Like, Registration completed successfully.
 For username choosing Admin/customer can get message “This user name is already 
exists”.
 If Admin/Customer missed anything to fill-up he/she can get message "Please give your 
email first".
 User/admin can get message like "Please give your pin number which is sent to your 
valid email account" for identity verification.…………………………………………………………………………..................................7
### 3.1.2-
As a user I am a customer. 
I want to search my desirable dress which I want to look at.
So that, I can get my dress as soon as possible.
Confirmation/Acceptance criteria:
 After signing up as customer with my email, in the search shop menu, customer will able to find 
the cloth easily. 
 If any product is not available than the page will pop customer out with message “Product not 
found”.
 Customer can see some products are already sorted by their category.
 Customer can categorize the product by their price, name.
 Customer can also see the stocked out products and can give a request to the admin to restock 
it.
### 3.1.3-
As a user I might be a customer or a admin. 
I want to login on the website.
So that, I can be able to buy (customer) or sell (admin) products.
Confirmation/Acceptance criteria:
 In order to login, Customer/Admin requires to have an email address, first name, last name, 
contact number
 Then customer/admin need to put password.
 After getting verification confirmation from email, login process will be completed.
 Customer/Admin can’t do the transection/order process without login.…………………………………………………………………………..................................8
### 3.1.4-
As a user: I am a customer.
I want to add my desirable cloths to cart. 
So that, I can give order my chosen dress.
Confirmation/Acceptance criteria:
 There will be displayed some dresses in the home page. From there Customer can add the dress 
to cart. The quantity, product id, customer name, address, id will be saved into Admin’s 
database.
 If Customer change his/her mind not to buy that product he can delete that product from cart.
The quantity, product id, name, address, id will be deleted from Admin’s database.
 Customer can also search product by name, price, material and can add them to cart.
 To add the products on cart and to proceed on buying that product Customer need to Register
and Login first. As the admin needs the customer information to process the orders. 
 Customer can see the payment and review option 
### 3.1.5-
As a user: I am a customer.
I want to change my registration password.
So that, I can get back my previous account in the clothing store.
Confirmation/Acceptance:
 Customer will click on the forgot password in the login section.
 Customer will get a verification number in my previously used email account.
 Admin will ask for that pin number.
 Customer will put that pin number and get a space to set a new password.
 Customer can recover his/her previously created account and edit my previous delivery 
address.
 Customer’s new data will be updated on Admin’s database.…………………………………………………………………………..................................9
### 3.1.6-
As a user I am a customer.
I want to give order and clear my payments.
So that, I can give order my cloths and get it as soon as possible.
Confirmation/Acceptance criteria:
 After signing up as provider with a unique email, I can see my name, address, phone 
number. 
 By shop id I can see the product details, quantity, payable amount for that product.
 I can see the payment method and choose one of them. After payment I can get 
confirmation on my valid email id.
 Admin can see my details and payment card id through database.
## 3.2 Non Functional Requirements
### 3.2.1 Security Requirements:
 • The system will use a secure database.
 • Normal users can just read or write information but they can not edit or modify existing
 information.
 • Encrypt users’ private and payment information.
 • Show the right content to the right audience.
### 3.2.2 Ethical Requirements:
 Giving customers their deserved amount of points.
 Keeping customer purchase history private.…………………………………………………………………………..................................10
### 3.2.3 Performance Requirements:
 Maximum people should be able to concurrently visit the website.
 Fast Response Time for User Login the average response time for user login after
 entering user name and password should be no more than 5 seconds and the maximum
 response time should be 10 seconds.
 Large number of users can make it’s performance slower.
### 3.2.4 Safety Requirements:
    • System use must not cause any harm to human users