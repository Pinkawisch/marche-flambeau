# Marche au flambeau – École de Corroy-le-Grand

Jeu de piste sur téléphone, sur le thème des contes, pour la marche au flambeau (boucles de 1 km et 3 km). Toute l'application est dans `index.html`, sans étape de construction.

- `/` : le jeu pour les familles (code de la carte d'équipe, choix de la boucle, postes).
- `/#equipe` : espace des enseignants (postes, idées, suivi des équipes, cartes à imprimer, scores, réglages).
- `/#idees` : boîte à idées guidée, pour la réunion des enseignants (mot de passe équipe).
- `/#mur` : mur de photos à projeter (mot de passe équipe).
- `/#stand` : stand d'accueil (activer une carte payée, total récolté).

Logo : `logo.png` (encre, sur parchemin) et `logo-clair.png` (pour fond sombre).

Données : Supabase, schéma `flambeau`, accessible uniquement par les fonctions `public.flambeau_*`. La position n'est envoyée que si l'équipe l'accepte au départ.
