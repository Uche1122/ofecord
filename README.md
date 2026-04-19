const express = require("express");
const app = express();
app.use(express.json());

let data = [];

app.get("/", (req,res)=>{
  res.send("Ofecord running 🚀");
});

app.get("/data",(req,res)=>{
  res.json(data);
});

app.post("/add",(req,res)=>{
  const {name, server} = req.body;
  data.push({
    name,
    server,
    joined: new Date()
  });
  res.send("Added");
});

app.listen(3000, ()=>console.log("Server running"));
