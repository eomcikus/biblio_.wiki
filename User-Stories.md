## Feature one: Books

- As a logged in user, I want to be able to create a new book
  * When I'm on the /books page:
     * I can make a new book entry
       * So I can share my favorite books with my friends. 
- As a logged in user, I want to be able to see all books
  * When I'm on the /books page:
     * I can view the books on a page
       * So I can learn about new books 
  *When I'm on the /books/:bookId page:
     * I can view a specific book and information about it and its reviews.
       * So I can decide if I want to read the book.
- As a logged in user, I can update books
  * When I'm on the /books/:bookId/edit page;
    * I can edit the book if i created this book entry
      *To keep others updated on my favorite books
- As a logged in user, I can delete books
  * When I'm on the /books/:bookId
     * I can delete the bookshelf
       * To keep my profile up to date


## Feature Two: Reviews
- As a logged in user, I want to be able to create a review
  * When I'm on a /:bookId page
     * I can leave a review for the book
        * To show what books I have read

- As a logged in user, I want to be able to read reviews
  * When I'm on a /:bookId page:
     * I can read the reviews for a book
        * To help me decide what I want to read next

- As a logged in user, I want to be able to edit my reviews
  * When I'm on the /:bookId page:
     * I can edit my review if I have left a review on that book
        * So I can keep my review up to date with my thoughts

- As a logged in user, I want to be able to delete my reviews
  * When I'm on the /:bookId page:
      * I can delete my review if I have left a review on that book
        * a modal will appear to ensure this is the action I want to take
           * So I can delete a review if I no longer want it to exist

