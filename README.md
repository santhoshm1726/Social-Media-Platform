// social.js
const express = require("express");
const app = express();
app.use(express.json());

let posts = [];
let postId = 1;

// Create Post
app.post("/post", (req, res) => {
  const post = {
    id: postId++,
    content: req.body.content,
    likes: 0,
    comments: []
  };
  posts.push(post);
  res.send("Post created");
});

// Like Post
app.post("/like/:id", (req, res) => {
  const post = posts.find(p => p.id == req.params.id);
  if (post) {
    post.likes++;
    res.send("Liked");
  } else {
    res.send("Post not found");
  }
});

// Comment
app.post("/comment/:id", (req, res) => {
  const post = posts.find(p => p.id == req.params.id);
  if (post) {
    post.comments.push(req.body.comment);
    res.send("Comment added");
  } else {
    res.send("Post not found");
  }
});

// Get all posts
app.get("/posts", (req, res) => {
  res.json(posts);
});

app.listen(3000, () => console.log("Server running on port 3000"));
