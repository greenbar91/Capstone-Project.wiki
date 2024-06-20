## Books
 * User get view all books
    * `GET api/books`
 * User can see individual books by ID with book details 
    * `GET api/books/<int:book_id>`
 * User can see their books
    * `GET api/books/my_books`
 * User can create a book
    * `POST api/books`
 * User can update their book
    * `PUT api/books/<int:book_id>`
 * User can delete their book
    * `DELETE api/books/<int:book_id>`

## Chapters
 * User can view a books chapters by ID
    * `GET api/books/<int:book_id>/chapters/<int:chapter_id>`
 * User can create a chapter for their book
    * `POST api/books/<int:book_id>/chapters`
 * User can update their chapters
    * `PUT api/books/<int:book_id>/chapters/<int:chapter_id>`
 * User can delete their chapters
    * `DELETE api/books/<int:book_id>/chapters/<int:chapter_id>`

## Reviews 
 * User can see all reviews for a book
    * `GET api/books/<int:book_id>/reviews`
 * User can post a review for a book
    * `POST api/books/<int:book_id>/reviews`
 * User can update their review
    * `PUT api/books/<int:book_id>/reviews/<int:review_id>`
 * User can delete their review
    * `DELETE api/books/<int:book_id>/reviews/<int:review_id>`

## Comments 
* User can view all comments on a chapter
    * `GET api/chapters/<int:chapter_id>/comments`
* User can create a comment on a chapter
    * `POST api/chapters/<int:chapter_id>/comments`
* User can update their comment on a chapter
    * `PUT api/chapters/<int:chapter_id>/comments/<int:comment_id>`
* User can delete their comment on a chapter
    * `DELETE api/chapters/<int:chapter_id>/comments/<int:comment_id>`

## Favorites
 * User can see their favorites
    * `GET api/favorites/my_favorites`
 * User can favorite a book
    * `POST api/favorites/<int:book_id>`
 * User can un-favorite a book
    * `DELETE api/favorites/<int:book_id>`