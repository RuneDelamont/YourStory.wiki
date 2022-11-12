# Landing Page
```
state: {
    session: {}
    authors: {}
    books: {}
    chapters: {}
    pages: {}
}
```


# Sign Up
```
state: {
    session: {
        user: { 
             id: Integer
             userName: String
             email: String
             firstName: String
             lastName: String
             }
    }
    authors: {}
    books: {}
    chapters: {}
    pages: {}
}
```

# Log In
```
state: {
    session: {
        user: { 
             id: Integer
             userName: String
             email: String
             firstName: String
             lastName: String
             }
    }
    authors: {
        author: {
              id: Integer
              userId: Integer
              firstname: String
              lastName: String
              penName: String
              email: String
              numBooks: Integer
              }
    }
    books: {
        book: {
            id: Integer
            authorId: Integer
            title: String
            publishDate: Integer
            numChapters: Integer
            }
    }
    chapters: {
           id: Integer
           bookId: Integer
           title: String
           numPages: Integer
    }
    pages: {
           id: Integer
           chapterId: Integer
           pageWords: String
    }
}
```


# Author Created
```
state: {
    session: {
        user: { 
             id: Integer
             userName: String
             email: String
             firstName: String
             lastName: String
             }
    }
    authors: {
        author: {
              id: Integer
              userId: Integer
              firstname: String
              lastName: String
              penName: String
              email: String
              numBooks: Integer
              }
    }
    books: {
        book: {
            id: Integer
            authorId: Integer
            title: String
            publishDate: Integer
            numChapters: Integer
            }
    }
    chapters: {
           id: Integer
           bookId: Integer
           title: String
           numPages: Integer
    }
    pages: {
           id: Integer
           chapterId: Integer
           pageWords: String
    }
}
```

# Book Creation
```
state: {
    session: {
        user: { 
             id: Integer
             userName: String
             email: String
             firstName: String
             lastName: String
             }
    }
    authors: {
        author: {
              id: Integer
              userId: Integer
              firstname: String
              lastName: String
              penName: String
              email: String
              numBooks: Integer
              }
    }
    books: {
        book: {
            id: Integer
            authorId: Integer
            title: String
            publishDate: Integer
            numChapters: Integer
            }
    }
    chapters: {
           id: Integer
           bookId: Integer
           title: String
           numPages: Integer
    }
    pages: {
           id: Integer
           chapterId: Integer
           pageWords: String
    }
}
```

# Chapter Creation
```
state: {
    session: {
        user: { 
             id: Integer
             userName: String
             email: String
             firstName: String
             lastName: String
             }
    }
    authors: {
        author: {
              id: Integer
              userId: Integer
              firstname: String
              lastName: String
              penName: String
              email: String
              numBooks: Integer
              }
    }
    books: {
        book: {
            id: Integer
            authorId: Integer
            title: String
            publishDate: Integer
            numChapters: Integer
            }
    }
    chapters: {
           id: Integer
           bookId: Integer
           title: String
           numPages: Integer
    }
    pages: {
           id: Integer
           chapterId: Integer
           pageWords: String
    }
}
```

# Page Creation
```
state: {
    session: {
        user: { 
             id: Integer
             userName: String
             email: String
             firstName: String
             lastName: String
             }
    }
    authors: {
        author: {
              id: Integer
              userId: Integer
              firstname: String
              lastName: String
              penName: String
              email: String
              numBooks: Integer
              }
    }
    books: {
        book: {
            id: Integer
            authorId: Integer
            title: String
            publishDate: Integer
            numChapters: Integer
            }
    }
    chapters: {
           id: Integer
           bookId: Integer
           title: String
           numPages: Integer
    }
    pages: {
           id: Integer
           chapterId: Integer
           pageWords: String
    }
}
```

# Sign Out
```
state: {
    session: {}
    authors: {}
    books: {}
    chapters: {}
    pages: {}
}
```
