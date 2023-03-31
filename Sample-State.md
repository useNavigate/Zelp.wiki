```js

{
  entities: {
    users: {
      1: {
        id: 1,
        username:"Gordon Famsay",
        email:"GFam@gmail.com",
        reviews:["29","12"],
        reviewsBusinesses:["11","25"],
        registeredBusinesses:[11]
      },
      2: {
        id: 2,
        username:"Karen Nerak",
        email:"mangerSummoner@netscape.com",
        reviews:["21","22"],
        reviewsBusinesses:["11","25"],
       


      },
      3: {
        id: 3,
        username:"Ash Ketchum",
        email:"ketchumAll@hotmail.com",
        reviews:["7"],
        reviewsBusinesses:["55"]
      }
    },
    business: {
      11: {
        id: 11,
        name: "Heaven's Kitchen",
        city:"New York City",
        state:"New York",
        zip_code:"11011",
        phone_number:"123-456-7890",
        price_range:"$$",
        category:"thai",
        reviews:["21","29"],
        reviewers:["1","2"],
        review_rating:5,
        owner_id:1

      },
      25: {
        id:25,
        name: "Taco Let's Go",
        city:"Queens",
        state:"New York",
        zip_code:"11333",
        phone_number:"917-456-7890",
        price_range:"$",
        category:"Mexican",
        reviews:["12","22"],
        reviewers:["1","2"],
        review_rating:4.5
 
      },
        55: {
        id:55,
        name: "Killa Pizza",
        city:"Brooklyn",
        state:"New York",
        zip_code:"11555",
        phone_number:"718-456-7890",
        price_range:"$",
        category:"Pizza",
        reviews:["7"],
        reviewers:["3"], 
        review_rating:3
      }
    },
    reviews: {
        7: {
           id: 7, 
           body: "Best restaurant ever ....",
           rating:"5",
           business_id:"55",
           user_id:"3"
        },
         12: {
           id: 12, 
           body: "Best taco ever ....",
           rating:"5",
           business_id:"25",
           user_id:"1"
        },
          21: {
           id: 21, 
           body: "I found a bug in my soup  ....",
           rating:"1",
           business_id:"11",
           user_id:"2"
        },
          22: {
           id: 22, 
           body: "WHERE IS THE MANAGER?....",
           rating:"1",
           business_id:"25",
           user_id:"2"
        },
         29: {
           id: 29, 
           body: "This place is amazing, ....",
           rating:"5",
           business_id:"11",
           user_id:"1"
        },

    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 25 }
}

```