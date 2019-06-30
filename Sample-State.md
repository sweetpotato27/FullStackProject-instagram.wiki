```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        display_name: "Not Safe For Work",
        username: "silk",
        website: "",
        bio: "NO SMASH BROS",
        profile_photo: "?",
      },
      2: {
        id: 2,
        display_name: "Cameron Getty",
        username: "cameronjgetty"
        website: "",
        bio: "editor @truecolormag \n student @sacstatesphoto",
        profile_photo: "?"
      },
      3: {
        id: 3,
        display_name: "Smeshie Ferdinand",
        username: "rosemarys.bebe"
        website: "",
        bio: "NOIDED--ABOLISH ICE",
        profile_photo: "?"
      },
      4: {
        id: 4,
        display_name: "Dylan",
        username: "oursociety.itcanbe"
        website: "",
        bio: "",
        profile_photo: "?"
      }
    },
    posts: {
      1: {
        id: 1,
        user_id: 1,
        caption: "_GAMEOVER_"
      },
      2: {
        id: 2,
        user_id: 1,
        caption: "Experience the inner... polylogue."
      },
      3: {
        id: 3,
        user_id: 2,
        caption: "Fly on print"
      },
      4: {
        id: 4,
        user_id: 2,
        caption: "Items from my garage (inspired by @coreyolsen)"
      },
      5: {
        id: 5,
        user_id: 3,
        caption: "baby's a quarter"
      },
      6: {
        id: 6,
        user_id: 3,
        caption: "publication logo / a dream i had"
      },
      7: {
        id: 7,
        user_id: 4,
        caption: "second look"
      },
      8: {
        id: 8,
        user_id: 4,
        caption: "what's the point"
      }
    },
    PostLikes: {
      1: {
        id: 1,
        user_id: 2,
        post_id: 5
      },
      2: {
        id: 2,
        user_id: 3,
        post_id: 2
      }
    },
    comments: {
      1: {
        id: 1,
        user_id: 4,
        post_id: 8,
        body: "YOU TELL ME DYLAN"
      },
      2: {
        id: 2,
        user_id: 3,
        post_id: 6,
        body: "Whoa sick :)"
      },
      3: {
        id: 3,
        user_id: 1,
        post_id: 4,
        body: "@homedepot"
      },
    },
      commentLikes: {
      1: {
        id: 1,
        user_id: 2,
        post_id: 8,
        comment_id: 1
      },
      2: {
        id: 2,
        user_id: 3,
        post_id: 6,
        comment_id: 2
      }
    }
  },
  errors: {
    login: ["Incorrect username/password combination"],
    comment: ["Comment cannot be blank."]
  },
  session: {
    current_user_id: 4
  }
};
```
#### [Home](https://github.com/BabyDylPo/FullStackProject-instagram/wiki)
#### [Schema](https://github.com/BabyDylPo/FullStackProject-instagram/wiki/Schema)
#### [MVP List](https://github.com/BabyDylPo/FullStackProject-instagram/wiki/MVP-List)
#### [Front End Routes](https://github.com/BabyDylPo/FullStackProject-instagram/wiki/Front-End-Routes)
#### [Back End Routes](https://github.com/BabyDylPo/FullStackProject-instagram/wiki/Back-End-Routes)