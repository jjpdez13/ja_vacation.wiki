## 4. Redux State Pseudocode

### Overall Structure
The Redux state is divided into logical slices: `session`, `spots`, and `reviews`.

```javascript
{
  session: { ... },
  spots: { ... },
  reviews: { ... }
}
```

### Detailed Slices

#### Session
Tracks user authentication status and details.
```javascript
session: {
  user: {
    id: 1,
    username: "john_doe",
    firstName: "John",
    lastName: "Doe",
    email: "john@example.com"
  }
}
```

#### Spots
Manages data related to properties.
```javascript
spots: {
  allSpots: [
    { id: 1, name: "Beach House", price: 200, location: "California" },
    { id: 2, name: "Mountain Cabin", price: 150, location: "Colorado" }
  ],
  spotDetails: {
    id: 1,
    name: "Beach House",
    description: "A beautiful beachfront property",
    reviews: [1, 2],
    images: ["image1.jpg", "image2.jpg"]
  }
}
```

#### Reviews
Stores reviews associated with specific properties.
```javascript
reviews: {
  spotId: 1,
  reviews: [
    { id: 1, userId: 1, rating: 5, comment: "Amazing stay!" },
    { id: 2, userId: 2, rating: 4, comment: "Great location!" }
  ]
}
```
