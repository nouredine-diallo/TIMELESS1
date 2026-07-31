# Atelier du Temps — build mobile

Projet Capacitor prêt à builder, généré à partir du jeu "Assemblage Montre.dc.html".

## Contenu

- `www/` — le jeu (HTML/CSS/JS), adapté mobile (safe-area iPhone, tactile, verrouillage paysage, React/Babel embarqués en local pour fonctionner hors-ligne).
- `ios/`, `android/` — projets natifs Capacitor.
- `codemagic.yaml` — pipeline cloud qui compile et signe l'app iOS puis la publie sur TestFlight, sans avoir besoin d'un Mac.

## Étapes pour tester sur ton iPhone (aucun Mac requis)

1. **Créer un dépôt GitHub** (privé si tu veux) et y pousser ce dossier :
   ```
   git remote add origin <url-de-ton-repo>
   git push -u origin main
   ```
2. **Compte Apple Developer Program** (developer.apple.com, 99$/an) — obligatoire côté Apple pour distribuer via TestFlight. C'est la seule dépense/action incontournable.
3. **Créer une clé API App Store Connect** (Users and Access > Integrations > App Store Connect API) et l'ajouter dans Codemagic (Teams > Integrations > App Store Connect) sous le nom `appstore_credentials` (ou modifier ce nom dans `codemagic.yaml`).
4. **Créer l'app dans App Store Connect** (My Apps > +) avec le bundle ID `com.atelierdutemps.montre` — juste la fiche, pas besoin de la publier.
5. **Compte Codemagic** (gratuit, codemagic.io), connecter le dépôt GitHub. Codemagic détecte `codemagic.yaml` automatiquement.
6. Lancer le build (`ios-testflight`). Codemagic compile, signe et envoie vers TestFlight tout seul.
7. Sur l'iPhone : installer l'app **TestFlight** (App Store), accepter l'invitation reçue par email — une seule fois. Ensuite, chaque nouveau build poussé sur `main` arrive automatiquement dans TestFlight, sans autre action.

## Tester en local avant tout ça

```
cd www
python -m http.server 8080
```
Puis ouvrir `http://<IP-de-ton-PC>:8080` depuis le Safari de l'iPhone (même wifi) pour valider l'affichage avant de builder.

## Pourquoi pas plus simple ?

iOS exige qu'un binaire natif soit signé par un compte Apple et que l'utilisateur valide une fois manuellement l'installation (hors App Store). Il n'existe aucune app store ni navigateur dans cette chaîne : Codemagic compile dans le cloud, TestFlight est uniquement le canal de livraison d'Apple pour les versions de test — l'app se comporte ensuite comme une vraie app installée.
