Models
  User
    has_many: :posts, :comments

    name:string [3-16 chars, present, unique]

  Post
    belongs_to: :user
    has_many: :comments

    user_id:int [present]
    title:string [50 chars max, present]

  Comment
    belongs_to: :user, :post

    body:text [200 chars max, present]

