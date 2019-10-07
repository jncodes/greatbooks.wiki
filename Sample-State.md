```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "avid_reader",
        book_ids: [4, 5, 9, 15, 24],
        shelf_ids: [54, 55, 56, 68],
        reviews: [34, 78, 86, 94],
      },
      4: {
        id: 4,
        username: "book_worm",
        book_ids: [7, 5, 19, 6, 45, 42],
        shelf_ids: [93, 94, 95],
        reviews: [36, 87, 79, 215, 43, 186],
      },
    books: {
      6: {
        id: 6,
        title: "To Kill a Mockingbird",
        author: "Harper Lee",
        genre: "Fiction",
        ...
      },
      24: {
        id: 24,
        title: "Between the World and Me",
        author: "Ta-Nehisi Coates",
        genre: "American History",
        ...
      },
    shelved_books: {
      5: {
        id: 5,
        book_id: 24,
        shelf_id: 96,
      },
      9: {
        id: 9,
        book_id: 73,
        shelf_id: 16,
      },
      ...
    },
    shelves: {
      94: {
        id: 94,
        name: "Reading",
        exclusive: true,
        user_id: 4,
        book_ids: [6, 76, 93, 214, 52],
      },
      54: {
        id: 54,
        name: "To-Read",
        exclusive: true,
        user_id: 1,
        book_ids: [68, 9, 24, 542],
      },
    reviews: {
      34: {
        id: 34,
        rating: 5,
        review: "Phenomenal!",
        user_id: 1,
        book_id: 6,
      },
      215: {
        id: 215,
        rating: 5,
        review: "",
        user_id: 4,
        book_id: 19,
      },
    ui: {
      loading: true/false
    },
    errors: {
      login: ["Username already taken."],
      addToShelf: ["Book already included on this shelf."],
    }
    session: { currentUserId: 1 }
  }
}
```