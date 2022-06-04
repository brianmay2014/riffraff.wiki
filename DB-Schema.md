
<img width="1213" alt="Screen Shot 2022-06-04 at 10 30 32 AM" src="https://user-images.githubusercontent.com/95456194/172018829-484e7735-9d4a-4f85-99ea-ebf5e6d1ca94.png">

Green boxes: Additional Features (if time allows, not full CRUD)
Purple box: Bonus Feature (if time allows)


```
Table users {
  id int [pk, increment]
  email varchar
  username varchar
  hashedPassword varchar
  pic_url varchar [null]
  bio varchar [null]
  createdAt datetime
  updatedAt datetime
}

Table riffs {
  id int [pk, increment]
  title varchar
  link varchar
  user_id int
  note varchar [null]
  createdAt datetime
  updatedAt datetime
}

Table comments {
  id int [pk, increment]
  user_id int
  riff_id int
  text varchar
  createdAt datetime
  updatedAt datetime
}

Table likes {
  id int [pk, increment]
  user_id int
  riff_id int
  createdAt datetime
  updatedAt datetime
}

Table follows {
  id int [pk, increment]
  follower_id int
  following_id int
  createdAt datetime
  updatedAt datetime
}

Table tags {
  id int [pk, increment]
  name varchar
  createdAt datetime
  updatedAt datetime
}

Table joinRiffsTags {
  id int [pk, increment]
  riff_id int
  tag_id int
  createdAt datetime
  updatedAt datetime
}

Ref: "users"."id" < "riffs"."user_id"

Ref: "users"."id" < "comments"."user_id"

Ref: "users"."id" < "follows"."follower_id"

Ref: "users"."id" < "follows"."following_id"

Ref: "users"."id" < "likes"."user_id"

Ref: "riffs"."id" < "likes"."riff_id"

Ref: "riffs"."id" < "joinRiffsTags"."riff_id"

Ref: "tags"."id" < "joinRiffsTags"."tag_id"

Ref: "riffs"."id" < "comments"."riff_id"
```