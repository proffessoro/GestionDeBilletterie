# Authentification de Korapass

Nous avons mis en place l'authentification **côté interface uniquement**. Elle simule l'inscription, la connexion, la déconnexion et la protection des pages avec une session enregistrée dans le navigateur (`localStorage`). Il n'y a pas encore de serveur : ce n'est **pas une sécurité réelle**.

- **Responsable de l'interface d'authentification :** Patrick
- **État décrit :** commit `7f5fe39` du 04/12/2026
- **Outils :** React, TypeScript, React Router

## 1. Pages ajoutées

| Route | Rôle | Contenu |
| --- | --- | --- |
| `/inscription` | Créer un compte | Nom complet, téléphone ou e-mail, mot de passe, confirmation, acceptation des conditions de démonstration |
| `/connexion` | Ouvrir une session | Téléphone ou e-mail, mot de passe |
| `/compte` | Gérer son compte | Nom, coordonnée, état de la session, accès aux billets et aux événements, déconnexion |

Les pages de connexion et d'inscription partagent un seul composant (`AuthAccessPage`). Un lien permet de passer de l'une à l'autre. Dans l'en-tête, on voit « Se connecter » sans session, et un accès au compte avec une session.

L'ancienne page de connexion réservée aux organisateurs (`/organisateur/connexion`) a été remplacée par ce parcours commun.

## 2. Données enregistrées

```ts
type DemoSession = {
  id: string;        // identifiant généré par crypto.randomUUID()
  name: string;      // nom affiché
  contact: string;   // téléphone ou e-mail
  createdAt: string; // date de création (ISO)
};
```

| Clé `localStorage` | Rôle | Supprimée à la déconnexion |
| --- | --- | --- |
| `korapass.session` | Indique qu'une personne est connectée | Oui |
| `korapass.profile` | Garde le profil pour préremplir la prochaine connexion | Non |

**Le mot de passe n'est jamais enregistré.** Il reste dans l'état temporaire du formulaire.

## 3. Fonctionnement

### Inscription et connexion

1. La personne remplit le formulaire.
2. L'interface vérifie les champs (voir le tableau ci-dessous).
3. Après un court délai qui simule un appel serveur (450 ms), elle écrit `korapass.profile` et `korapass.session`.
4. Elle redirige vers la page demandée au départ, ou vers `/compte` par défaut.

Si une session existe déjà, `/connexion` et `/inscription` redirigent automatiquement.

| Vérification | Quand | Message affiché |
| --- | --- | --- |
| Nom d'au moins 2 caractères | Inscription | « Indiquez votre nom pour personnaliser votre compte. » |
| Coordonnée d'au moins 6 caractères | Les deux | « Saisissez un numéro ou une adresse e-mail valide. » |
| Mot de passe d'au moins 6 caractères | Les deux | « Utilisez au moins 6 caractères pour cette démonstration. » |
| Mots de passe identiques | Inscription | « Les deux mots de passe ne correspondent pas. » |
| Conditions acceptées | Inscription | « Acceptez les conditions pour créer le compte de démonstration. » |

Seule la **longueur** est contrôlée : le format du numéro ou de l'e-mail ne l'est pas.

### Déconnexion

Le bouton « Se déconnecter » de `/compte` supprime uniquement `korapass.session`, puis renvoie vers `/connexion`. Le profil, les billets, les événements et les brouillons restent dans le navigateur.

## 4. Protection des pages

| Accès | Routes |
| --- | --- |
| Public | `/`, `/connexion`, `/inscription`, page introuvable |
| Session requise | `/compte`, `/evenements/:eventId`, `/reservation/*`, `/mes-billets`, `/organisateur/*` (scanner compris), `/design-system` |

Les routes protégées sont regroupées sous le composant `ProtectedRoutes` :

```mermaid
flowchart TD
    A[Ouverture d'une page protégée] --> B[Vérification de votre session…]
    B --> C{korapass.session existe ?}
    C -- Oui --> D[Afficher la page demandée]
    C -- Non --> E[Rediriger vers /connexion<br>en gardant l'adresse demandée]
    E --> F[Connexion ou inscription]
    F --> G[Retour à l'adresse demandée]
```

Extrait simplifié :

```tsx
if (!session) {
  return (
    <Navigate
      to="/connexion"
      replace
      state={{ from: `${location.pathname}${location.search}${location.hash}` }}
    />
  );
}
return <Outlet />;
```

À noter : `/reservation/connexion` n'est pas une page d'authentification. C'est l'étape où l'acheteur indique où recevoir ses billets.

## 5. Fichiers concernés

| Fichier | Contenu |
| --- | --- |
| `src/app/routes.tsx` | `ProtectedRoutes`, `AuthAccessPage`, `AccountPage`, déclaration des routes |
| `src/app/local-store.ts` | Lecture et écriture dans `localStorage` |
| `src/index.css` | Styles des pages d'accès, de vérification et de compte |
| `docs/LOGIN_CHANGES.md` | Résumé des changements |

## 6. Comportements vérifiés

Testés le 04/12/2026 dans un navigateur automatisé (Chromium), sur la version compilée.

| Scénario | Résultat |
| --- | --- |
| Ouvrir une page protégée sans session | Redirection vers `/connexion` |
| Ouvrir `/mes-billets`, puis s'inscrire | Retour sur `/mes-billets` |
| Actualiser après connexion | La session est conservée |
| Ouvrir `/connexion` avec une session | Redirection vers `/compte` |
| Chercher le mot de passe dans `localStorage` | Absent |
| Se déconnecter | Session supprimée, profil conservé |
| Revenir en arrière après déconnexion | Retour à `/connexion` |

## 7. Limites connues

| Limite | Conséquence | Correction proposée |
| --- | --- | --- |
| Aucune vérification d'identité | N'importe quelle coordonnée avec 6 caractères de mot de passe ouvre une session | Vérification par le backend |
| Le profil précédent est réutilisé | Sur le même navigateur, une autre personne reçoit le nom et l'identifiant de la première (reproduit en test) | Réutiliser le profil seulement si la coordonnée est identique |
| Billets et brouillons non liés à un compte | Une autre personne sur le même appareil peut les voir | Rattacher les données à l'utilisateur côté serveur |
| Session sans expiration, modifiable dans le navigateur | La protection peut être contournée | Session ou jeton géré et contrôlé par le serveur |
| Aucun rôle | Toute session accède à l'espace organisateur et au scanner | Rôles acheteur, organisateur et agent de contrôle |
| `crypto.randomUUID()` exige HTTPS ou `localhost` | Sur une adresse réseau en `http://`, la première connexion reste bloquée sur « Connexion… » (reproduit en test) | Tester en HTTPS, ou faire générer l'identifiant par le serveur |

## 8. Suite : authentification côté serveur

**Point à trancher avant de coder :** l'interface actuelle demande un **mot de passe**, alors que `docs/API_CALLS.md` prévoit l'envoi et la vérification d'un **code par SMS ou e-mail**. Il faut choisir l'une des deux méthodes (ou définir comment les combiner), car ce choix change les écrans et l'API.

Le backend devra ensuite :

- [ ] créer les comptes et vérifier l'identité ;
- [ ] gérer la session, son expiration et son renouvellement ;
- [ ] contrôler les rôles et les autorisations à chaque requête de l'API ;
- [ ] limiter les tentatives répétées ;
- [ ] stocker les mots de passe sous forme hachée, si le mot de passe est retenu.

Côté interface, il faudra remplacer l'écriture locale de la session par les appels à l'API et gérer leurs erreurs.
