# routes.js
const express = require("express");
const router = express.Router();

// Sample job route
router.get("/jobs", (req, res) => {
  res.json([
    { id: 1, title: "Frontend Developer" },
    { id: 2, title: "Backend Developer" }
  ]);
});

// Sample candidate route
router.get("/candidates", (req, res) => {
  res.json([
    { id: 1, name: "John Doe", skills: ["Node.js", "React"] }
  ]);
});

module.exports = router;
