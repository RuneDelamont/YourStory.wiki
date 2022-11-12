# User
***

* Create user
   * POST /api/user/signup

* User login
   * GET /api/user/login

* Update user
   * PUT /api/user/:userId

* Delete user
   * DELETE /api/user/:userId

# Authors
***

* Create author
   * POST /api/authors

* Get authors
   * GET /api/authors

* Get author by id
   * GET /api/authors/:authorId

* Get author books
   * GET /api/authors/:authorId/books

* Edit author
   * PUT /api/authors/:authorId

* Delete author
   * DELETE /api/authors/:authorId

# Books

* Create Book
   * POST /api/books/

* Get Books
   * GET /api/books/

* Get Book by Id
   * GET /api/books/:bookId

* Update Book
   * PUT /api/books/:bookId

* Delete Book
   * DELETE /api/books/:bookId


# Chapters

* Create chapter
   * POST /api/chapters

* Get Chapters
   * GET /api/chapters

* Get Chapter by Id
   * GET /api/chapters/:chapterId

* Update Chapter
   * PUT /api/chapters/:chapterId

* Delete Chapter
   * DELETE /api/chapters/:chapterId

* Get chapters by Book
   * GET /api/books/:bookId/chapters


# Pages
***

* Get page by chapters
   * GET /api/chapters/:chapterId/pages

* Create a page
   * POST /api/chapters/:chapterId/pages

* Get a page by id
   * GET /api/chapters/:chapterId/pages/:pageId

* Update a page
   * PUT /api/chapters/:chapterId/pages/:pageId

* Delete a page
   * DELETE /api/chapters/:chapterId/pages/:pageId