**Welcome to the PHP-SRS wiki!**

This is a sales reporting system which for a Health Pharmacy. This system is a web application based on PHP.
Our main function is recording sales data and output reports for weekly and monthly, and the quantity as well. We also have authorization function such as login function for security reason. 

Our team based on 3 members, a scrum master which is the team leader and 2 team members. Our development life cycle based on sprint. Our team management tool include Trello, Toggl, Facebook Message, and Github.

**Development Process**
**Sprint1**

We are using the PHP framework and comparing with Zend, CakePHP and CodeIgniter. And finally, our scrum master choose to use CodeIgniter which follows MVC model, lightweight, secure and researching. After basic setting， a simple database was set up, and because the first sprint was focused on authentication, so the table of the database was just a simple one contains 3 fields which were id, username, and password. We use sha1 method to encode the password in the database to increase the security. The time-consuming stuff is the CSS. Then the register page and login function code have finished.

![](https://raw.githubusercontent.com/longkim/PHP/master/pic/Interface_Login.png)

**Development Process**
**Sprint2**

Most of the work for this project was finished in sprint 2. Based on the requirement, this is a basic version, and we can still continue to develop this project. Currently, the main function was shown as pages below with screenshot.

**Logon:**

This is related to the function of authentication, which allows the administrator to use this system, in this way to protect the business secret.

![Logon](https://github.com/longkim/PHP/blob/master/pic/Logon%20Page.png?raw=true)


**Welcome Page:**

This is the main menu page for this system, which allows the user to get in each function easily with the function title above the page.

![Welcome Pgae](https://github.com/longkim/PHP/blob/master/pic/Welcome%20Page.png?raw=true)


**Sales Page:**

This is the page for shown all sales information in tables. The table information includes the details such as sale & products ID, name, gender, address, total amount, balance, shipping & payment status, and date. This will offer the user an overview of all types of information.

![Sales Page](https://github.com/longkim/PHP/blob/master/pic/Sales%20Page.png?raw=true)


**User Table:**

This is the inside structure of user information in SQL which related to the authentication function. In this stage of version, we only offer administrator offer user information with SQL mode by type in by hand, no UI page for this. This is for the security reason, but we can add this in the future if needed.

![User Table](https://github.com/longkim/PHP/blob/master/pic/User%20Table.png?raw=true)


**Product Table:**

This is the structure of product table in SQL. Include the product name, description, product type, quantity, and status. These are all basic information of a product for our user.

![Product Table](https://github.com/longkim/PHP/blob/master/pic/Product%20Table.png?raw=true)


**Sales Table:**

This is the structure of sales table in SQL. Include sales & product ID, customer name, gender, address, amount, balance, shipping & payment status, and date.

![Sales Table](https://github.com/longkim/PHP/blob/master/pic/Sales%20Table.png?raw=true)


**Report Page:**

As the requirement from product owner, we need a graphic report chart. So we offer a report page to show the sales analysis with the percentage  in pie chart.

![Report page](https://github.com/longkim/PHP/blob/master/pic/Report%20Page.png?raw=true)


**CSV file:**

The requirement shows we need a CSV file readable access in excel. So we develop a function to export the data into excel file. The file inside structure shows as below.

![CSV file](https://github.com/longkim/PHP/blob/master/pic/CSV%20file.png?raw=true)


**Backup Page:**

This function was not in the requirement, but our team decided to develop it because this a basic redundancy for each system dealing with data. This offers a more reliability for this sales system. The backup page shows as below.

![Backup page](https://github.com/longkim/PHP/blob/master/pic/Backup%20Page.png?raw=true)


