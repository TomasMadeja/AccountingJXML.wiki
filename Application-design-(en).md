### Team Assignments
Project was divided into three functional layers + documentation and each part was given to one of us:
* <a href="https://github.com/TomasMadeja">Tomáš Madeja</a> - Database
* <a href="https://github.com/MartinTrubelik">Martin Trubelík</a> - Functionality
* <a href="https://github.com/MonikaLezatkova">Monika Ležatková</a> - Graphical user interface (GUI)
* <a href="https://github.com/Zdendav">Zdeněk David</a> - Web, Wiki

### Database design
Data was required to be stored inside a database. We have chosen to use eXist-db. It is an open source database on XML technology. Unlike most similar database systems it allows working with XQuery and XSLT. We store the owner who is unique and makes all of the business transactions in the database. For him we collect his incomes and expenditures and count the resulting profit/loss for selected periods. We also store individual invoices. Each invoice has personal and contact information on the business partner with whom the deal was concluded the quantity and the price of each item the shipping address and the issue and billing of invoice date. All of the data must be written to the individual columns of the invoice table. Because all tests before data storage are performed on a functional layer it was not necessary to prepare complex constraints but all stored data is expected to be valid.

### Functionality design
Functionality is a layer that connects a database with a graphical user interface. All requests from the graphical user interface must be filled, the data entered into the application validated whether they meet the expected format and check if all required items are filled in and then write to the database. This communication works both ways. When calculating the resulting amount for a defined period it is needed read the saved data from the database calculate the sum of the individual invoices and then write the total result to the user.

### Graphical user interface design
The first application design was created in Swing, but due to incompatibility with a development environment other than IDEA, easier work and precise definition and modification of css we have decided to switch to JavaFX.