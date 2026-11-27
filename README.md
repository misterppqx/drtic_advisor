# DRTIC Advisor — version Grist

La page `index.html` est un site statique : elle envoie chaque évaluation dans une table Grist et lit les avis publiés pour afficher la moyenne et les derniers commentaires. Il n'y a ni PHP ni base de données à héberger.

---

## 1. Créer le document Grist

Créez un document (par exemple « DRTIC Advisor ») avec une table **`Avis`** et les colonnes ci-dessous. **Les identifiants de colonnes doivent être exactement ceux-ci**, en respectant les majuscules. L'identifiant apparaît dans le panneau de droite, onglet Colonne.

| Identifiant   | Type                  | Réglage                                                                 |
|---------------|-----------------------|-------------------------------------------------------------------------|
| `Note`        | Entier                | —                                                                       |
| `Type`        | Choix                 | Options : Aide ponctuelle · Assistance technique · Accompagnement de projet · Formation / animation · Autre |
| `Commentaire` | Texte                 | —                                                                       |
| `Auteur`      | Texte                 | —                                                                       |
| `Date`        | Date et heure (Europe/Paris) | Formule déclenchée `NOW()`, cochée « Appliquer aux nouveaux enregistrements » |
| `Masque`      | Bascule (Toggle)      | Cochez-la pour retirer un avis de la page publique                      |

## 2. Règles d'accès (indispensable)

Ouvrez **Règles d'accès** dans le panneau de gauche.

**Règles spéciales**
- Décochez « Autoriser les éditeurs à modifier la structure ».

**Règles par défaut** : ajoutez la règle
- Condition : `user.Access != OWNER` → **tout refuser** (R, U, C, D en rouge)

**Règles de la table `Avis`** (« Ajouter des règles de table », dans cet ordre)

| # | Condition                                   | R (lire) | U (modifier) | C (créer) | D (supprimer) |
|---|---------------------------------------------|:--------:|:------------:|:---------:|:-------------:|
| 1 | `user.Access != OWNER and rec.Masque`        | refusé   | —            | —         | —             |
| 2 | `user.Access != OWNER`                       | autorisé | refusé       | autorisé  | refusé        |

Enregistrez.

> Si vous ne voulez **pas** de synthèse publique : à la règle 2, mettez R sur « refusé », puis dans `index.html` réglez `AFFICHER_SYNTHESE: false`. Les avis restent alors visibles de vous seul.

**Accès public** : menu Partager → Gérer les utilisateurs → Accès public **activé**, rôle **Éditeur**. Ce rôle est nécessaire pour qu'un visiteur anonyme puisse créer une ligne. Les règles ci-dessus l'empêchent de modifier, supprimer ou lire quoi que ce soit d'autre que les avis non masqués.

**Vérification** : ouvrez le lien du document dans une fenêtre de navigation privée. Vous ne devez voir que la table `Avis`, sans les lignes masquées, et ne pouvoir rien modifier.

## 3. Configurer la page

En haut du `<script>` de `index.html`, renseignez :
- `GRIST_DOC_URL` : l'adresse du document copiée depuis votre navigateur (ex. `https://grist.numerique.gouv.fr/o/docs/abc123XYZdef456/DRTIC-Advisor`)
- `TABLE_ID` : `Avis`
- éventuellement `TYPES`, qui doit rester identique aux options de la colonne `Type`.

## 4. Mettre en ligne

Déposez `index.html` et `badge-drtic.png` sur n'importe quel hébergement statique : GitHub Pages, un dossier de votre cPanel, un serveur de la DRAAF… Envoyez une note test, elle doit apparaître dans Grist.

## Modération
- **Retirer un avis de la page** : cochez `Masque` dans Grist.
- **Supprimer** : supprimez la ligne.
- **Tableau de bord** : ajoutez dans le même document une page de graphiques ou un résumé par `Type`. Elle restera privée grâce à la règle par défaut.

## Limites à connaître
- Le délai entre deux envois et le pot de miel anti-robot se jouent dans le navigateur. Ils arrêtent les doubles clics et les robots basiques, pas un envoi malveillant direct sur l'API. En cas d'abus, coupez l'accès public le temps de nettoyer.
- Si l'instance Grist n'autorise pas l'accès public ou les appels depuis un autre site, le navigateur affichera une erreur dans la console : « Grist a refusé l'envoi » ou une erreur CORS. Dans ce cas, utilisez le formulaire natif de Grist ou la version PHP.

## En cas de problème
Ouvrez la console du navigateur (F12) :
- une erreur `KeyError` signale un identifiant de colonne mal orthographié ;
- une erreur `403` / `access denied` signale une règle d'accès ou un accès public manquant.
