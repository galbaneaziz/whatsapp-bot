# 🤖 Bot WhatsApp × Claude AI

Bot WhatsApp intelligent propulsé par l'IA Claude d'Anthropic.

---

## 📁 Structure du projet

```
whatsapp-bot/
├── src/
│   └── index.js        ← Serveur principal
├── .env.example        ← Modèle des variables d'environnement
├── .env                ← VOS clés secrètes (ne jamais partager)
├── .gitignore
├── package.json
└── README.md
```

---

## 🚀 Déploiement sur Railway (gratuit)

### Étape 1 — Créer un compte Railway
1. Allez sur https://railway.app
2. Connectez-vous avec GitHub (créez un compte GitHub si nécessaire)

### Étape 2 — Mettre le code sur GitHub
1. Créez un nouveau dépôt GitHub (https://github.com/new)
2. Nommez-le `whatsapp-bot` (privé)
3. Uploadez tous les fichiers du projet

### Étape 3 — Déployer sur Railway
1. Sur Railway → "New Project" → "Deploy from GitHub repo"
2. Sélectionnez votre dépôt `whatsapp-bot`
3. Railway détecte automatiquement Node.js et démarre

### Étape 4 — Ajouter les variables d'environnement
Dans Railway → votre projet → onglet "Variables" → ajoutez :

```
WHATSAPP_TOKEN      = [votre token Meta]
PHONE_NUMBER_ID     = [votre ID numéro]
VERIFY_TOKEN        = [votre mot secret]
ANTHROPIC_API_KEY   = [votre clé Anthropic]
```

### Étape 5 — Obtenir votre URL publique
Railway → Settings → Networking → "Generate Domain"
Vous obtenez une URL du type : `https://whatsapp-bot-production.up.railway.app`

---

## 🔗 Configurer le Webhook sur Meta

1. Allez sur Meta for Developers → votre app → WhatsApp → Configuration
2. Dans "Webhook", cliquez "Modifier"
3. URL de rappel : `https://VOTRE-URL-RAILWAY.up.railway.app/webhook`
4. Token de vérification : le mot secret que vous avez mis dans `VERIFY_TOKEN`
5. Cliquez "Vérifier et enregistrer"
6. Abonnez-vous à l'événement `messages`

---

## ✅ Tester le bot

Envoyez un message WhatsApp à votre numéro Business.
Le bot doit répondre automatiquement en quelques secondes.

---

## 🛠️ Personnaliser le bot

Dans `src/index.js`, modifiez le `system` prompt pour adapter
le comportement du bot à votre entreprise :

```javascript
system: `Tu es l'assistant de [NOM ENTREPRISE].
Notre spécialité est [DESCRIPTION].
Nos horaires sont [HORAIRES].
...`
```

---

## 📞 Support
En cas de problème, vérifiez :
- Les logs Railway (onglet "Deployments" → "View Logs")
- Que toutes les variables d'environnement sont bien renseignées
- Que le webhook est bien vérifié sur Meta (statut vert)
