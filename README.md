# Photo → Gemini → Telegram (iPhone)

Une page web unique (`index.html`) qui, ouverte dans Safari sur un iPhone posé et branché :
1. prend une photo toutes les X minutes avec la caméra arrière ;
2. l'envoie à Gemini (Google AI Studio, free tier) avec ton prompt ;
3. t'envoie la réponse sur Telegram.

Il n'y a pas de serveur. La clé Gemini et le token Telegram sont saisis dans la page et restent dans le `localStorage` de l'iPhone. Le fichier ne contient aucun secret.

## Mise en place (environ 10 min)

### 1. Bot Telegram
1. Dans Telegram, ouvre **@BotFather**, envoie `/newbot` et note le **token** (`123456:ABC…`).
2. Envoie un message quelconque à ton nouveau bot (ouvre-le via le lien `t.me/…` donné par BotFather, puis *Démarrer*).
3. Dans la page, colle le token puis clique sur **🔍 Trouver mon chat_id** : le champ se remplit tout seul.

### 2. Clé Gemini
Va sur https://aistudio.google.com/apikey et clique sur *Create API key*. Le modèle par défaut est `gemini-3.5-flash-lite` (gratuit, peu saturé). S'il est saturé, la page essaie automatiquement `gemini-flash-lite-latest` puis `gemini-3.8-flash`.

### 3. Sur l'iPhone
1. Ouvre l'URL GitHub Pages dans **Safari** et autorise la caméra.
2. *Réglages* : colle la clé, le token et le chat_id, choisis l'intervalle, puis **Enregistrer**.
3. **Tester Telegram**, puis **📸 Une fois** pour valider toute la chaîne.
4. **▶︎ Démarrer**.
5. Pour que ça tienne dans la durée :
   - *Réglages iOS → Luminosité et affichage → Verrouillage automatique → Jamais* (la page demande aussi un Wake Lock) ;
   - *Réglages → Accessibilité → Accès guidé* : active-le, puis triple-clic sur le bouton latéral pour verrouiller Safari sur la page ;
   - laisse l'iPhone branché, avec la page au premier plan. Si Safari passe en arrière-plan, iOS coupe la caméra et la minuterie.

## Comportement
- Si la photo ne contient aucune question, Gemini répond `RIEN` et rien n'est envoyé. Décoche l'option pour tout recevoir.
- *Joindre la photo* envoie l'image avec la réponse en légende.
- En cas d'échec réseau ou API, un nouvel essai a lieu après 5 s. Les erreurs apparaissent dans le journal à l'écran.
- Free tier : à 1 photo toutes les 5 min, on fait 288 requêtes par jour. Vérifie les quotas dans AI Studio si tu descends à 1 min.
