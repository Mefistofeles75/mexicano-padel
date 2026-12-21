# Opsætning af "Tilmelding via link" (Firebase, gratis)

1. Gå til https://console.firebase.google.com og log ind med din Google-konto.
2. Tryk **Opret et projekt** (Create a project). Kald det f.eks. `mexicano-padel`. Google Analytics kan slås fra.
3. **Authentication**: vælg Build → Authentication → Get started → fanen *Sign-in method* → **Anonymous** → slå til → Save.
4. **Firestore**: vælg Build → Firestore Database → Create database → vælg placering `eur3 (europe-west)` → start i *production mode*.
5. **Regler**: i Firestore, fanen *Rules*: slet alt og indsæt indholdet af `firestore.rules` fra repoet → Publish.
6. **Web-app**: tryk tandhjulet → Project settings → under *Your apps* tryk web-ikonet `</>` → giv den et navn → Register app. Kopiér det objekt der hedder `firebaseConfig` (apiKey, authDomain, projectId …).
7. **Domæne**: Authentication → Settings → *Authorized domains* → Add domain → `mefistofeles75.github.io`.
8. Send `firebaseConfig` til Claude (det er ikke hemmeligt – det er beregnet til at ligge i en web-app), så bliver det lagt i `firebase-config.js`.
