# IA Coach Santé - Starter Kit (Backend + Frontend)

Ce projet est prêt à être uploadé sur GitHub et déployé directement :
- Backend Node.js sur Render
- Frontend HTML/CSS/JS sur Vercel

## Structure du projet
```
ia-coach-sante-starter/
├── backend/
│   ├── server.js
│   ├── package.json
│   ├── .env.example
│   └── render.yaml
└── frontend/
    ├── index.html
    └── vercel.json
```

---

## 1) Backend (Render)

### server.js
```js
require('dotenv').config();
const express = require('express');
const fetch = require('node-fetch');
const app = express();
app.use(express.json());

const OPENAI_API_KEY = process.env.OPENAI_API_KEY;
app.post('/api/generate-plan', async (req, res) => {
  try {
    const user = req.body;
    const prompt = `Tu es un coach nutrition et sport. Voici les infos : ${JSON.stringify(user)}. Donne un plan clair (calories, menus 3 jours, programme sport 3 jours, liste de courses).`;
    const response = await fetch('https://api.openai.com/v1/chat/completions', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${OPENAI_API_KEY}`
      },
      body: JSON.stringify({
        model: 'gpt-4o-mini',
        messages: [
          {role: 'system', content: 'Tu es un coach santé précis et motivant.'},
          {role: 'user', content: prompt}
        ],
        max_tokens: 900
      })
    });
    const data = await response.json();
    const text = data.choices?.[0]?.message?.content || JSON.stringify(data);
    res.json({plan: text});
  } catch (err) {
    console.error(err);
    res.status(500).json({error: 'Erreur serveur'});
  }
});

app.listen(3000, () => console.log('API prête sur port 3000'));
```

### package.json
```json
{
  "name": "ia-coach-sante-backend",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": { "start": "node server.js" },
  "dependencies": {
    "dotenv": "^16.0.0",
    "express": "^4.18.0",
    "node-fetch": "^2.6.7"
  }
}
```

### .env.example
```
OPENAI_API_KEY=sk-xxxx
```

### render.yaml
```yaml
services:
  - type: web
    name: ia-coach-sante-backend
    env: node
    plan: free
    buildCommand: "npm install"
    startCommand: "npm start"
```

---

## 2) Frontend (Vercel)

### index.html
```html
<!doctype html>
<html>
<head>
  <meta charset="utf-8" />
  <title>IA Coach Santé</title>
  <style>
    body { font-family: sans-serif; max-width: 600px; margin: auto; padding: 2em; }
    form { display: grid; gap: 0.5em; }
    input, select, button { padding: 0.5em; border-radius: 6px; }
    pre { background: #f4f4f4; padding: 1em; border-radius: 6px; white-space: pre-wrap; }
  </style>
</head>
<body>
  <h1>Ton Coach Santé IA</h1>
  <form id="form">
    <input name="age" placeholder="Âge" value="30" />
    <input name="weight" placeholder="Poids (kg)" value="75" />
    <input name="height" placeholder="Taille (cm)" value="175" />
    <select name="goal">
      <option>perte de poids</option>
      <option>prise de masse</option>
      <option>bien-être</option>
    </select>
    <input name="allergies" placeholder="Allergies" />
    <input name="diet" placeholder="Régime (ex: vegan)" />
    <input name="equipment" placeholder="Équipement dispo" value="haltères" />
    <button type="submit">Générer mon plan</button>
  </form>
  <pre id="result"></pre>

  <script>
    document.getElementById('form').addEventListener('submit', async (e) => {
      e.preventDefault();
      const body = Object.fromEntries(new FormData(e.target).entries());
      document.getElementById('result').textContent = '⏳ Génération...';
      const res = await fetch('https://ia-coach-sante-backend.onrender.com/api/generate-plan', {
        method:'POST',
        headers:{'Content-Type':'application/json'},
        body: JSON.stringify(body)
      });
      const json = await res.json();
      document.getElementById('result').textContent = json.plan;
    });
  </script>
</body>
</html>
```

### vercel.json
```json
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/index.html" }
  ]
}
```

---

## 3) Déploiement rapide
1. **Backend Render**
   - Crée un repo `backend/` → push → connecte à Render → ajoute `OPENAI_API_KEY`.
2. **Frontend Vercel**
   - Crée un repo `frontend/` → push → déploie sur Vercel.
   - Dans `index.html`, assure-toi que l’URL de l’API Render est correcte.

✅ Résultat : ton IA Coach Santé est **100% fonctionnelle, gratuite et accessible publiquement**.

