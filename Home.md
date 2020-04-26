## Project structure
* Monolith Domain-driven RESTful Web-application;
* DB inside;
* OAuth2 authentication;
* Heroku deployed.
## Tasks
# 1. Tables:
* Table of books(Sorted or separate tables by first character) (id|name|author|genre|release_date|is_available|local_popularity):
    * availability table could be separated from main;
    * field is_available should be updatable for some roles;
* Table of clients(could be also sorted by surname) (id|name|surname|client_card_id|is_debtor);
* Table of client_cards (id|client_id|book_id|booking_date|is_booked|returning_date);
* Table of client_statistics (id|client_id|registration_date|discount|book_donatinos|donations).
# 2. REST API:
* GET requests:
    * get client (client_id);
    * get client with statistics (client_id);
    * get all client books (client_id);
    * get client's book (client_id, book_id);
    * get client history(client_id);
    * get books by name (book_name);
    * get free books by name (book_name);
    * get books by author (author_name);
    * get page of books by genre (books_genre, page_number, page_size);
    * get page of books by genre and popularity (books_genre, page_number, page_size, by_popularity);
    * get page of books popularity ( page_number, page_size, by_popularity);



