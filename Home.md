Project structure:
* Monolith Domain-driven RESTful Web-application;
* DB inside;
* OAuth2 authentication;
* Heroku deployed.
Tasks:
1. Tables:
* Table of books(Sorted or separate tables by first character) (id|name|author|genre|is_available):
    * availabiliti table could be separated from main;
    * field is_available should be updatable for some roles;
* Table of clients(could be also sorted by surname) (id|name|surname|client_card_id|is_debtor);
* Table of client_cards (id|client_id|book_id|booking_date);
* Table of client_statistics (id|client_id|registration_date|discount|book_donatinos|donations).
2. 
