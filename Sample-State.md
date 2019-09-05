```js
{
  entities: {
    movies: {
      1: {
        id: 1,
        title: "marvel endgame",
        genre: "superhero",
        body: "This movie is about the endgame",
        year: 2019,
        length: 190,
        rating: "PG 13"
      },
      2: {
        id: 2,
        title: "matrix",
        genre: "action",
        body: "This movie is about dodging bullets",
        year: 1994,
        length: 145,
        rating: "Rated R"
      },
      3: {
        id: 3,
        title: "inception",
        genre: "blows your mind",
        body: "Dream within a dream",
        year: 2010,
        length: 155,
        rating: "Rated R"
      }
    },
    users: {
      1: {
        id: 1,
        username: "jwashere",        
      },
      2: {
        id: 2,
        username: "moviewatcher",
      }
    }
    myList: {
      1: {
        id: 1
        user_id: 1
      }
    }
    myListItem: {
      1: {
        id: 1
        list_id: 1
        movie_id: 2
      }
    }
    Likes: {
      1: {
        id: 1
        user_id: 2
        movie_id: 1
      }
    }
  errors: {
    login: ["Incorrect username/password combination"],
    searchBar: ["Movie does not exist"],
  },
  session: { currentUserId: 25 }
}
```