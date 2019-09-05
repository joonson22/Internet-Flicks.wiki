```js
{
  entities: {
    movies: {
      1: {
        id: 1,
        title: "marvel endgame",
        genre: "superhero",
        rating: 4
      },
      2: {
        id: 2,
        title: "matrix",
        genre: "action",
        rating: 4
      },
      3: {
        id: 3,
        title: "inception",
        genre: "blows your mind",
        rating: 5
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
        movie_ids: [1,2]
      }
    }
}
```