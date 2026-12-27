# nova-inbox
Assistant IA de gestion des demandes clients 

const express = require("express");

const app = express();
const PORT = 3000;

app.use(express.json());

app.get("/", (req, res) => {
  res.send("Bienvenue sur NOVA INBOX 🚀");
  });

  app.listen(PORT, "0.0.0.0", () => {
    console.log(`NOVA INBOX fonctionne sur le port ${PORT}`);
    });
    