# socanet-pilotage — Planning & pointage Socanet Services

Application de planning, pointage et suivi des heures (Socanet Nettoyage).

- `server.js` : serveur Node.js ≥ 22 sans dépendance (base SQLite intégrée, sessions, droits par rôle, sauvegarde nocturne).
- `public/` : interface (gestion sur ordinateur, pointage sur téléphone).
- Aucune donnée personnelle dans ce dépôt : les salariés, contrats et heures sont chargés au premier démarrage depuis `seed.json`, fourni uniquement sur le serveur.

Variables : `PORT` (3000), `DATA_DIR`, `BACKUP_DIR`, `SETUP_TOKEN` (création du compte administrateur), `TZ=America/Martinique`.

## Ouverture depuis GNH ERP

GNH ERP (porte d'entrée du groupe, dépôt `gnh-erp`) ouvre cette appli au dirigeant sans mot de passe : il l'envoie sur
`/sso?t=<laissez-passer>`, signé avec une clé partagée, valable 30 secondes, pour cette appli seulement et une seule fois.
Le laissez-passer n'ouvre que le compte `admin` désigné dans GNH ERP ; les autres comptes gardent leur connexion habituelle.

Variables : `GNH_SSO_APP` (code de l'appli affiché par GNH ERP) et `GNH_SSO_SECRET` (clé affichée une seule fois par GNH ERP).
Sans ces deux variables, la porte `/sso` n'existe pas.

## Variables de paie pour GNH ERP

Un administrateur ou un gestionnaire qui utilise l'appli publie le récapitulatif du mois en cours et du mois précédent (mêmes règles que l'écran « Clôture »). GNH ERP le lit par `GET /api/gnh/payroll?month=AAAA-MM`, appel signé avec `GNH_SSO_SECRET` ; lecture seule.
