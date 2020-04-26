## Project structure
* Monolith Domain-driven RESTful Web-application;
* DB inside;
* OAuth2 authentication;
* Heroku deployed.
## Tasks
# 1. Tables:
* Table books(Sorted or separate tables by first character) (id|name|author|genre|release|is_available|local_popularity):
    * availability table could be separated from main;
    * field is_available should be updatable for some roles;
* Table clients(could be also sorted by surname) (id|name|surname|birth_day|client_card_id|is_debtor);
* Table client_cards (id|client_id|book_id|booking_date|is_booked|returning_date);
* Table client_statistics (id|client_id|registration_date|discount|book_donatinos|donations).
# 2. REST API:
* GET requests:
    * get client (client_id);
    * get client with statistics (client_id);
    * get client by book (book_id);
    * get all client books (client_id);
    * get client's book (client_id, book_id);
    * get client history(client_id);
    * get books by name (book_name);
    * get free books by name (book_name);
    * get books by author (author_name);
    * get page of books by genre (books_genre, page_number, page_size);
    * get page of books by genre and popularity (books_genre, page_number, page_size, by_popularity);
    * get page of books popularity ( page_number, page_size, by_popularity);
* POST requests:
    * create client (client_name, client_surname, birth_day);
    * create book (client_id, book_name, author, genre, release);
* PUT requests:
    * update book status(client_id, book_id);
    * rename client (client_id, new_name);
    * update client's surname(client_id, new_surname);
* DELETE requests:
    * delete client (client_id);
    * delete book (book_id);


