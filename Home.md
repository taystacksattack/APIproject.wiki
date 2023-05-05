Working State definition as of 05.May.2023

```js 
store = {
  session: {},
  spots: {
    [spotId]: {
      spotData,
      SpotImages: [imagesData],
      Owner: {
        ownerData,
      },
    },
  },
  reviews: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        ReviewImages: [imagesData],
      },
    },
    user: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        Spot: {
          spotData,
        },
        ReviewImages: [imagesData],
      },
    },
  },
  bookings: {
    user: {
      userData //of the user making the reservation
      [bookingId]: {
        bookingData,
        Spot: {
          spotData,
        },
      },
    },
  },
};
```