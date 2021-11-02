![](https://i.imgur.com/NT5xyiV.png)


# Code for Schema
```
table users {
  id integer
  userName string
  email string
  hashedPassword string
  createdAt timestamp
  updatedAt timestamp
  }
  
table song{
    id integer
    title string
    user_id integer
    artist string
    length integer
    likes integer
  }
  
table comments{
  user_id integer
  song_id integer
  content string
}

table likes {
  user_id integer
  song_id integer
}

table playlist {
  user_id integer
  song_id integer
  title string
}

Ref: "song"."user_id" < "users"."id"

Ref: "comments"."user_id" < "users"."id"

Ref: "comments"."song_id" < "song"."id"

Ref: "likes"."song_id" < "song"."id"

Ref: "likes"."user_id" < "users"."id"

Ref: "playlist"."user_id" < "users"."id"

Ref: "playlist"."song_id" < "song"."id"
```