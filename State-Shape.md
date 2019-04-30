```{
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
        post_type: image, 
        title: "Me and my boys", 
        body: "Taught them a new word today! 'Dracarys'", 
        attachments: [], 
        likes: [6, 42]
      }, 
      2: {
        id: 2, 
        userId: 2, 
        post_type: text, 
        title: "Went to the top today", 
        body: "View from the top of the Wall is amazing!  Kinda creepy to think what might be out there though...", 
        attachments: [], 
        likes: [73, 4, 67]
      }, 
    }, 
    follows: { 
      2: {}, //key is a user_id
      12: {}, 
    }, 
    likes: {
      76: {}, //key is a post_id
      67: {}, 
    }, 
  session: {
    currentUser: 2,
  }, 
  errors: {
    login: ["Invalid credentials"],
    posts: ["Post cannot be blank"],
}