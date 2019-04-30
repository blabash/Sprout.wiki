```javascript
{
  entities: {
    users: {
      1: {
        id: 1, 
        username: "Daenerys Targaryen", 
        postIds: [1, 27, 5], 
        likes: [3, 72, 22],
        profilePicUrl: "https://i.imgur.com/FhsQMfP.jpg"
      }, 
      2: {
        id: 2, 
        username: "Jon Snow", 
        postIds: [12, 16], 
        likes: [7, 132, 1],
        profilePicUrl: "https://i.imgur.com/FhsQMfP.jpg"
      } 
    }, 
    posts: {
      1: {
        id: 1, 
        userId: 1, 
        postType: image, 
        title: "Me and my boys", 
        body: "Taught them a new word today! 'Dracarys'", 
        imageUrl: "https://i.imgur.com/FhsQMfP.jpg", 
        likes: [6, 42]
      }, 
      2: {
        id: 2, 
        userId: 2, 
        postType: text, 
        title: "Went to the top today", 
        body: "View from the top of the Wall is amazing!  Kinda creepy to think what might be out there though...", 
        imageUrl: "https://i.imgur.com/FhsQMfP.jpg", 
        likes: [73, 4, 67]
      }, 
    }, 
    follows: { 
      2: {
        id: 2,
        userId: 1,
        followerId: 2,
      },
      12: {
        id: 12,
        userId: 2,
        followerId: 1,
      } 
    }, 
    likes: {
      76: {
        id: 76,
        userId: 2,
        postId: 1,
      },
      67: {
        id: 67,
        userId: 3,
        postId: 4,
      }, 
    }, 
  session: {
    currentUser: 2,
  }, 
  errors: {
    login: ["Invalid credentials"],
    posts: ["Post cannot be blank"],
}