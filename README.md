# Plateforme SMS — Service Client (U'mob)

Interface web pour envoyer des SMS aux clients depuis le fichier « Infos Service Client », via la passerelle TextBee (Android).

- 3 943 comptes clients embarqués (recherche par nom, code, contact, téléphone, email)
- Envoi SMS via l'API TextBee (clé API + Device ID configurés dans la page, stockés en local)
- Onglet Conversations : historique envoyés/reçus, réponse rapide
- Onglet Modèles : modèles de messages avec variables {nom} {contact} {code} {date}
- Verrou par mot de passe au chargement

## Déploiement

Site statique : déployé sur Vercel (import GitHub). Tout push sur `main` = redéploiement automatique.
