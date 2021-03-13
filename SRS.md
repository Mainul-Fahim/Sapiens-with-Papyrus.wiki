# 1. Introduction
## 1.1 Purpose
“A room without books is like a body without a soul.” Books are known as the closest object to human beings. Even Book is considered as best friend of human beings. But there are certain International books which are not very available in our country. And those are very expensive which are available. Sometimes people may want to read books of very good quality instead of local prints. And sometimes people may want to read expensive books in local print which they can afford. And there are some talented youth writers in our country who wants to publish their writings as a novel or else. But because of chance or maybe lack of proper platform, they are unable to proceed. So, the “**Sapiens with Papyrus**” (SWP) web application is intended to provide an efficient solution for Booklovers who want to buy customized books as well as young prominent youth writers who want to publish their writings and bookish users who want to gossip about books using the internet as sole medium. It will enable book lovers to buy books by customizing each parts like cover, page, local print, white print, novel size, textbook size book etc. Moreover it will enable young writers to publish, print their own writings, their own book. Our platform will connect book enthusiasts to discuss about books and share their thoughts on different books. There will be a section called Book Adda (discussion).There will be an admin panel which will control and maintain everything.
## 1.2 Intended Audience
This project is for books enthusiasts. This has been implemented under the guidance of course professor. The intended readers of this document are the developers of the site, testers, web app owners, Admin team, managers and coordinators. 
## 1.3 Intended Use
Our online platform will ensure customized book services to users and publishing support to writers. And it is important because it allows book users to get books which are rare, books with their own paper choice, own cover choice and own book size choice. And also it will help those youths who have immense writing skills and knowledge, inspire them to write
And youths will be directed to a good direction rather than bad. So our platform will save money, time, searching and energy of users.

## 1.4 Product scope
Technologies are making people's lives very much easier nowadays.80% people of in our country have a smartphone. Nowadays it has become the basic needs of human being. Online people can buy anything they want with just one or two clicks on a smartphone. They don’t even have to move outside. Product is delivered to his/her house. So our online platform has a huge scope. As there are no popular customized book platforms or platforms like us where customized books, as well as the book, thought sharing and young writer’s corner exists, so our platform has a huge scope.

## 1.5	Risk Definitions
### 1.5.1 Server crash
Server may crash. It is often seen that many popular websites server is down. So this needs to be kept under close observation. 
### 1.5.2 Password
User password is very important element. If the password is not properly validated than anything can possible. So, maintain users highest security will be a major concern.

### 1.5.3 Database Management
As there are so many features, so database needs to be managed well. Inch of displacement can lead to huge disaster.

### 1.5.4 Payment Protection
As user will purchase using credit card or other transactions, payment gateway should be proper and secure. If it get any leak than money will be hacked.

### 1.5.5 Requirements Inflation Explanation
 As the project progresses more and more features that were not identiﬁed at the beginning of the project emerge that threaten estimates and timelines.
# 2. Overall Description
##  2.1 User Classes and characteristics
There are 4 types of Users on this platform.
### 2.1.1 Admin 
The Administrator is the super user and has complete control over all the activities that can be performed. The administrator also manages the list of available books, post etc. The administrator can also view and delete entries in the any list. Administration will be allowed create users. The creation will result in the user login and password to be emailed to the user at the mentioned user e-mail account. Administrator can remove user entirely from the system. The system will allow users to login with the password if they already possess a valid account on the system. The system will protect the password and other user information and ensure that will not be viewable by other expect the administrator.
### 2.1.2 Normal User 
The Normal user only viewing the products it is not essential to be registered or to be logged in. Anyone can view products existing in the system. But only registered users can publish their writings as a novel or else.
### 2.1.3 Premium user 
The Premium user will be able to use special discount coupon. A normal User will be able to be a Premium user after fullfilling some criteria. Premium user will have E-wallet, special card and Time based discount (activates during the specified time span).
### 2.1.4 Author 
There are some talented youth writers in our country who wants to publish their writings as a novel or any book. These writers will be known the author user. Author user can post, comment in the Book Adda (discussion) section. Author user can send their writing, publish their customize books and also buy customize books.
##  2.2 User Needs
Our project “**Sapiens with Papyrus**” (SWP) helps Book lovers peoples who read international expensive books in local print. By using our application these people can order online Normal Books and also international expensive books in local print, which they need to sit at home and within a certain amount of time can get the delivery. The user can print customized books likes Changes Font size, page quality. If the user provided pdf copy they will able to print customized books. User can order multiple customized copies of a book in a single order. The user can shortlist his/her favourite item as a list for future reference. The user gives option with various modes of payment (online payment through credit/debit cards, via net or mobile banking or cash on delivery) out of which he chooses one. The chose mode of transaction is carried therefore by proper verification and authentication of bank details. The user can contact with us via phone call or via message. User can ask for an assistance or can give feedback on a particular aspect.
## 2.3 Operating Environment 
The Operating environment is given below:
1.	Database Configuration: SQLchemy
2.	Operating System: Linux and Windows (Used for developing) , can used by users who have internet connections on any operating environment
3.	Platform: Web Application(Django)
4.	Database Configuration: Django IBM DB2
5.	Framework: Django
6.	Design (HTML, CSS, Bootstrap)
7.	Programming language (Python, JavaScript)

### 2.4 Constraints	
As this online application, internet connection is constraint. Internet connection is crucial for the application to fetch data from the database over the internet.
1.	There is no maintainability of back up so availability will get affected.
2.	Limited to HTTP/HTTPS.
3.	No multilingual support
### 2.5 Assumptions 
1.	The User account’s username and password maybe hard coded.
2.	Any user cannot edit their account information.
3.	User use an operating system which support internet browsing.
4.	The user has some previous knowledge of using browser.
5.	Allowing users to edit their account details (username, password, mailing address, etc.)
6.	All things will be happen according to the plan inshallah.
# 3. Specific Requirements

### 3.1 Functional Requirements
The web application has three types of users (consumer based) the Authors, the normal users and the Premium users. And lastly the admin users or the super keys. First the consumer-based users.



### Normal User/Premium User: 
**As** a normal user or Premium User
**I want** to purchase my own customized books and also have the leverage of putting my thoughts on it. **So that** I can have my own customize books which meets my comfort of reading and also with the feedback the other users can make decision easily before having it. 
### Confirmation/Acceptance:  
### Search: 
A search bar where-
1.	He/she can write the name of the book from our catalogue and the search bar will suggest one. 
2.	It will also suggest the other functionalities like about customization option which we will describe later on or the tracking the orders and so on. 
### PDF Link Box: 
1.      If the book is not in our storage then there is another option of pdf link drop. 
        Which will help to get the pdf version of the book and print it. 
2.	Once the pdf link is dropped then our storage will upgrade that. Which means a new book will be added. 
### Customization:
 Either the book is on our storage or the pdf version the customer will get-
1.	An own customization option where the size of fonts, page size, types of page, the thickness of the page and many other options.
2.	But for pdf the page number should be mentioned. There will be recommend feature. 
### Cart: 
**The cart** will show the total orders and the amount. Also, the add or remove option.
### Payment: 
There will be three types of payment option-
1.	One will be cash on delivery.
2.	The mobile financial services (BKASH/UCASH) and 
3.	The last one will be through cards (VISA/MASTERCARD). 
4.	The customer has to put billing address. Here the E-cash wallet will be merged. 
### Wallet (E-cash): 
1.	Every registered customer will have a wallet (E-cash) where they can add or request money. 
2.	Which can be used for purchasing products also it will be he helpful for varies obtained offers where the amount will be added to the wallet. 
### Tracking Order: 
Once the customer has confirmed an order it will take three steps- 
1. One is preparing to print, printing and ready to ship. 
2. The customer can track the order. 
3. And on the first step where it is preparing to print the customer can cancel his order. 
### Book Review: 
1.	After certain of purchasing the book the customer will be asked to write review the book and rate the book. 
2.	It will help the other customers to make decision before purchasing it. 
### Discussion Forum: 
        Discussion forum for the readers and premium customers where 
        they can ask or put their thoughts over certain topic. 
**Subscription:** 
1.        This is only for those who want to be the premium user.
          This will include-
          the subscriber user will get special discounted price over every product.
          Free delivery until subscription end. 
2.      Can publish own book or comic.
3.      One can also submit writings for monthly magazine(Technology, business, culture).

### Author:
**As** an Author
**I want** to print option to publish my own book. 
**So that** it can be my own publication and I don’t have to wait for the publishers to publish my book. 

### Confirmation/Acceptance:  
1. A publish request option where the authors can submit their doc file of the book. 
2. A page for the rising stars where the author has to write down the summary of the book which help the other users to buy the book or not. 
3. Own customization option and number of books to print. 

### Admin User: 
**As** an Admin User.
**I want** to have a full control over the web application and user friendly. 
**So that** it will be helpful to manage for the authorized admin users. 
### Confirmation/Acceptance:  
1.	An authorized login option full name, ID and password. An email notification over every login. 
2.	A stop request option where the admin has to specify a number of request after that the request will be stopped until he/she finish previewing every request. 
1.	Specific Id generates for every customer. Login and Logout time of admin user which will help to determine how many hours he/she worked. 
2.	Filter option for comments and review. 
3.	Prewritten replies which will help the Chabot’s. Auto generate mail for new offers to the users. 
4.	Ban user option for violating rules.
5.      Access to all E-books(Comic, Monthly magazine).
6.      But the user has to pay when he/she needs physical copy.
### All Users: 
**As** a User.
**I want** to have a full support to know more information about the service and communication.
**So that** I can decide easily about purchasing and other services.
### Confirmation/Acceptance:  
1.	A Chatbot to communicate easily.
2.	Mail notification for new offers.
3.	Registration which includes mail, password, phone number and address.

## 3.2 Non-Functional Requirements:

### 3.2.1 Performance Requirements
1.	The system has to be able to deal large number of requests and queries swiftly without getting the system lagged.
2.	Response time for search, getting any queries and also submitting information will be quick and swift. Responses must not take any more then few seconds.
1.	The system will be built and designed with keeping easy accessibility in focus.it has to be user friendly. Less bugs will necessarily improve much smooth use. 
1.	The system shall be available to users 24 hours a day, 7 days a week.  For maintenance no more than one hour a week should be needed.
### 3.2.2 Safety Requirements
1.	No harmful content will be permitted which can offend users in any way.
2.	User’s personal information will be safely kept for the extreme security measures.
3.	Transaction safety of users will be ensured.
4.	The website will use Renewable energy powered servers which ensures environment safety.  
### 3.2.3 Security Requirements
1.	SSL Certificates encrypts sensitive information to ensure that any data is unreadable to everyone other than the destination server.
2.	Users will be able to access only their own personal information and not of other users.
3.	They cannot edit or modify anything except their personal and some other information. As we have different types of users so every user has access constraints. Purchases will be handled through a secure server to ensure the protection of user’s credit card and personal information.
### 3.2.4 Error Handling
Any type of errors should be automatically detected and fixing must be immediate. However if few unexpected error occurs an error message will be provided to keep the user interested and engaged with the website rather than leaving them. Also using prompts to take them back to other areas of the site will be included. Personalized error messages will be provided to make them part of the website to keep the users logged in. 
 
