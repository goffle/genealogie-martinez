# Généalogie Martinez

L'arbre des ancêtres de Cécile Martinez : Cúllar, en Andalousie, La Courneuve et Aubervilliers, l'Aisne, la Seine-et-Marne et le Loiret.

- `index.html` : la page, en ligne sur la page GitHub du dépôt. Huit vues : le récit, qui s'ouvre en premier, l'arbre, les personnes, la carte, les faits, les journaux, les documents (actes, recensements, fiches militaires), et ce qui reste à trouver.
- `arbre-martinez.json` : toutes les personnes, avec leur numéro Sosa (1 pour Cécile, le père de n est 2n, sa mère 2n+1), les documents (clé `actes`), les faits, les articles de journaux et les pistes.
- `recit.json` : une seule histoire suivie, en chapitres. Dans un texte, `[mots](cle)` relie un passage au fait qui porte cette `cle` : la page ouvre le fait, et le fait ramène au passage.
- Chaque fait a une `cle`, une `image`, une `legende` et, quand il y en a, un `credit` et un `credit_url`. L'image est d'abord celle de l'acte, dans `actes/`, ou de l'article, dans `journaux/`. Sinon, c'est une photo ou un dessin de `recit/`. Les photos viennent de Wikimedia Commons, avec leur auteur et leur licence. Les dessins sont faits par une intelligence artificielle et la légende le dit.
- `actes/` : les images des documents. `journaux/` : les images des articles.

Le champ `preuve` d'une personne dit d'où vient le lien : `acte` (lu dans un acte), `officiel` (fichier de l'INSEE), `famille` (dit par la famille), `recoupe` (probable, pas prouvé), `arbre` (arbre d'un amateur, non vérifié).

Un fait porte le lien de son document (`lien`, `document`), ou la raison pour laquelle il n'en a pas (`manque`).

Les images viennent des archives départementales (la cote est dans le texte du document), de la base Léonore des Archives nationales, de Mémoire des hommes, d'Aurelia, la bibliothèque numérique d'Orléans, de Geneanet, de Google Livres et de Wikimedia Commons (le nom de l'auteur et la licence sont dans le texte). Les articles lus sur Retronews ont seulement un lien : ses conditions interdisent de reproduire l'image.

Ce dépôt est public : aucune date, adresse ni image sur une personne vivante.
