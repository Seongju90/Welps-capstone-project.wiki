```js
store = {
  session: {},
  restaurants: {
    allRestaurants: {
      [restaurantId]: {}
   },
    singleRestaurant: {
       Owner: {}
       RestaurantImages: []
    }
  },
  reviews: {
    user: {
      [reviewId]: {
        User: {},
        Restaurant: {},
        ReviewImages: [],
      },
    },
  },
};
```