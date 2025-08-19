# GTI INVEST — Next.js (pro) avec pages légales

> **Avertissement** : Démo éducative. Aucune promesse de gains ni intégration de paiement réel.

## Lancer en local
```bash
npm i
npm run prisma:generate
npx prisma migrate dev --name init
npm run dev
```
Ouvre http://localhost:3000

## Déploiement Vercel (URL publique directe)
1. Crée un repo GitHub et pousse le contenu.
2. Sur Vercel → New Project → importe le repo.
3. Variables d’environnement à créer :
   - `DATABASE_URL` (ex: Postgres managé ou `file:./dev.db` pour test)
   - `APP_NAME="GTI INVEST"`
   - `COMPANY_NAME`, `COMPANY_EMAIL`, `COMPANY_ADDRESS`, `COMPANY_PHONE`
4. Deploy → tu obtiens ton lien public (ex: `https://gti-invest.vercel.app`).

## Pages
- `/` (accueil), `/profile`, `/dashboard`
- Légal : `/mentions-legales`, `/cgu`, `/politique-de-confidentialite`
- API : `POST /api/profile` (enregistre un profil), `GET /api/profile` (dernier profils)

## Personnalisation
- Styles : `app/globals.css`
- Multiplicateur démo : `lib/finance.js` (`computeExpected`)
