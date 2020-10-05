Welcome to the Mybooks-React-Redux wiki!

User Stories
As a normal user, I want to be able to quickly find books to read.

Do we want to have a search bar at the top?
As a typical user, I want to find new books in a specific genre.

As a typical user, I want to categorize my books on my bookshelf.

As a typical user, I want to be able to see all reviews on a book I am interested in.

I want to write and see reviews on the same book page.

I want to keep track of my status for books (reading, finished, haven't started).

I want to follow authors.

I want books suggested to me based on my prior reading history or preferences list.

Do we want to limit number of preferences at sign up? (max 3)



Features - MVP
Landing page
(not logged in)
sign up fields
log in
information about the website
intermediate create account function page?
book genre preferences
books you've read already
Home page - My Books list Page
(logged in)
search field (api fetch to google books)
list of created bookshelves(named whatever they please) with books
image of book(api fetch)
Book page:
book reviews
ability to add reviews
search page:
list of books that meet search criteria
has books information
book images
book reviews



Additional features
nav bar
a more robust search
Landing page
adding search functionality for people without accounts/not logged in.
creating a way for them to create an account when they try to add a book to a shelf
random quotes
description of site
potentially "infinite" scrolling
My books page
personal notes
alphabetical side scroller for book collection
review section
search page
add discover option suggestions based on genre or previously read authors
profile page
ability to edit personal information, genres
individual book page
ratings



Table
Table Model

Pages & Routes
nav bar for all pages
search field get request, post with selected text in search field as a redirect to search results page. limit search to title an author (for now)
user dropdown menu
name logo redirect to main page (your bookshelf)
Landing Page
sign in form generated with 'get', submit with 'post' email and password
registration form generated with 'get', submit with 'post' firstName, lastName, email, password, confirmPassword
Utilize Bcrypt for user authentication & authorization (storing password hash to database).
intermediate registration page
button form generated with 'get', submitted with 'post' with list of selected options
Home Page
bookshelf list with links that represent shelves
shelf with pages that can be clicked to go through, stretch will be to change to carousel with dropdown
ability to jump to spots in list based on alphabetical
book notes a text field with ability to add more
book info table use API to fetch
get request for all books on shelf?
pages to load a limited number of books
Profile page
get request from user table
post request for editing profile
redirect to intermediate genre selection form
Book Page
get fetch for book info (genre title author reviews pages)
personal Review (might have to do separate since can't alter API)
post a review option
post option to add to bookshelf
get request on user table that includes shelf
Search Page
post results from search rendered link list
limit to 10, possible stretch to make it more dynamic.


USER AUTH FEATURE PACKET
User Story
As an unauthorized user
I want to be able to login to the website via form
in order to access my private information

Models
User
username
email
hashedPassword
tokenId
Endpoints
/

redirect to /user

Sketches?
Landing

Registration FEATURE PACKET
User Story
as an unauthorized user, I want to be able to sign up via a form, in order to access the app and register, ater register, I want to initiate my profile by adding favorite genres

Models
dependent on

User
username
email
hashedPassword
tokenId
Endpoints


BOOK FEATURE PACKET
User Story
As an authorized user, after checking token, I want to be able to see information about my books In order to read user reviews

Models
dependent on

User

username
email
hashedPassword
tokenId
Book

Author
Title
Description
publicationYear
to be built

migration to add reviews_id
Endpoints.
/books/:id

Sketches?
Model

USER FEATURE PACKET
User Story
As a user that wants to record my reading history,
I want to be able to create shelves based on specific criteria
So that I can easily see and categorize what I have read before, still reading, to read etc..

scroll through bookself dropdown info bar book notes add and delete a bookshelf add and delete a book from a bookshelf move or copy over a book to a different bookshelf book status

Models
User
username
email
hashedPassword
tokenId
Endpoints
---/user

search feature FEATURE PACKET
User Story
as a registerd user I want to search for books by title or author so that I can add them to my bookshelf or read reviews

Models
dependent on book model for title and author

Endpoints
/search-results

Sketches?

Profile FEATURE PACKET
User Story
as a registerd user, I want to see and add and delete my genre information so that others can see what I am interested in genres

Models
dependent on

User

username
email
hashedPassword
tokenId
Genre

name
join table Users_Genre

user_id
genre_id
Endpoints

Genres FEATURE PACKET
User Story
As a registering user, I want to be able to select my favorite genres and pick books with specific genres, So that I can get relevant information in searches.

Models
dependent on

User

username
email
hashedPassword
tokenId
Book

Author
Title
Description
publicationYear
to be built

Genre

name
join table User_Genre

user_id
genre_id
join table Book_Genre

book_id
genre_id
Endpoints
/genres

redirect to /user