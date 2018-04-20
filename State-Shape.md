```js
{
  entities: {
    ingredients: {
      1: {
        id: 1,
        name: "Chicken eggs",
        description: "A great source of protein",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg",
      },
      2: {
        id: 2,
        name: "Flour",
        description: "The white stuff",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg",
      },
      3: {
        id: 3,
        name: "Water",
        description: "H20",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg",
      }
    },
    users: {
      11: {
        id: 11,
        username: "StanJobs",
        first_name: "Stan",
        last_name: "Jobs",
        email: "Occupations@apples.com",
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg",
        location: "San Francisco, USA",
        pantry: [1, 2],
        groceries: [2],
        saved_recipes: [],
        authored_recipes: [14]
      }
      13: {
        id: 13,
        username: "BobGates",
        first_name: "Bob",
        last_name: "Gates",
        email: "fences@micro.com",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg",
        location: "Seattle, USA",
        pantry: [2, 3],
        groceries: [1],
        saved_recipes: [],
        authored_recipes: []
      },
    },
    pantries: {
      1: {
        id: 1,
        user_id: 21,
        name: "My Pantry",
        ingredients: [1, 2, 3],
      }
    }
    recipes: {
      14: {
        id: 14,
        author_id: 11,
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg",
        ingredients: [1, 2],
        directions: "First put an egg into a cup..."
      }
    },
    
  ui: {
    loading: true/false,
    modal: true/false,
    searchResults: []
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signup: ["Password length is too short (minimum 6 characters)"]
    recipe_form: ["Please complete required fields"],
  },
  session: {
    currentUser: {
      id: 21,
      username: "LTomlinson",
      first_name: "LaDamian",
      last_name: "Tomlinson",
      email: "lightning@jousters.com"
      img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg",
      location: "San Diego, USA",
      pantry: [1, 2, 3],
      groceries: [1, 2, 3],
      saved_recipes: [14],
      authored_recipes: []
    }
  }
}
```