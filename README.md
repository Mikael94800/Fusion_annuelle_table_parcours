# Fusion annuelle – Table_parcours

Widget Grist autonome pour importer un classeur Excel (.xlsx) dans la table `Table_parcours`.

## Fonctionnalités
- Vérifie les intitulés de colonnes (les 14 colonnes attendues).
- Lit le premier onglet du classeur XLSX sans bibliothèque externe ni CDN.
- Convertit CodeParcours et les champs numériques en nombres.
- Convertit Cycle en choix unique et Niveau / TypeParcours en listes de choix.
- Affiche un aperçu avant import.
- Repère les doublons sur `CodeParcours + AnneeScolaire` (dans Grist et dans le fichier).
- Ajoute uniquement les lignes nouvelles et valides; aucune suppression ou modification de lignes existantes.

## Colonnes attendues
`CodeParcours, AnneeScolaire, Cycle, RangPriorite, NomParcours, Partenaire, NbMax, NBAttribue, CoutUnitaire, CoutTotal, A_Attribuer, TypeParcours, Niveau, NombreSeances`

## Mise en place Grist
1. Ouvrir le document Grist et créer un widget personnalisé.
2. URL du widget (une fois GitHub Pages activé) : `https://mikael94800.github.io/Fusion_annuelle_table_parcours/`
3. Autoriser l'accès en lecture/écriture au widget.
4. Vérifier que la table s'appelle exactement `Table_parcours` et que les identifiants de colonnes correspondent.
5. Les colonnes Cycle (choix), Niveau (choix multiples), TypeParcours (choix multiples) doivent autoriser les valeurs de choix utilisées. Les choix connus sont listés dans le code; les valeurs inattendues sont averties dans l'aperçu, mais doivent être ajoutées/validées dans les options Grist avant import.

## Choix connus
- Cycle : EE, EM
- Niveau : TPS, PS, MS, GS, CP, CE1, CE2, CM1, CM2, ULIS, UEEA, UPE2A
- TypeParcours : Histoire/Patrimoine, Arts visuels, Sciences & Nature, Sciences humaines, Cinéma, Philosophie, Sciences & Techniques, Art & Sport, Audiovisuel, Musique, Archéologie, Gastronomie, Histoire de l'art, Théâtre, Danse, Spectacle vivant, Métiers d'art, Livre, contes, écriture

## Publication GitHub Pages
Dans le dépôt, aller à **Settings > Pages**, choisir **Deploy from a branch**, branche `main`, dossier `/(root)`, puis enregistrer. L'adresse du widget sera celle indiquée ci-dessus.

## Sécurité / limites
- Aucun CDN ou script externe.
- Import en ajout seulement; doublons ignorés.
- XLSX : le widget lit le premier onglet. Fichiers protégés, formats XLS anciens et fonctions avancées Excel ne sont pas pris en charge.
- Les valeurs inconnues de choix sont averties : avant de les importer, s'assurer que la colonne Grist les autorise.
