# Deployment

Voor het deployen van mijn app gebruik ik Heroku en na het koppelen van mijn Github repo aan een heroku app werkte het vrijwel meteen.
Ik heb hiervoor een procfile aan moeten maken wat Heroku verteld wat te runnen en een stukje code om het te laten runnen op de juiste port:

```javascript
const port = process.env.PORT || 5500;
```

Pas nadat ik een verbinding had met MongoDB kreeg ik problemen met Heroku, want die kon namelijk niet de login zien van de database want die stonden hidden in mijn .env file. Na wat research bleek dat je in Heroku ook environment variables kan opslaan dus heb ik de benodigde info ook daarin gezet.
Write about what deployment services you researched and how you deployed your web application.