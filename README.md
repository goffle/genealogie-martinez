# Généalogie Martinez

L'arbre des ancêtres de Cécile Martinez : Cúllar, en Andalousie, La Courneuve et Aubervilliers, l'Aisne, la Seine-et-Marne et le Loiret.

- `index.html` : la page, en ligne sur la page GitHub du dépôt. Huit vues : le récit, qui s'ouvre en premier, l'arbre, les personnes, la carte, les faits, les journaux, les documents (actes, recensements, fiches militaires), et ce qui reste à trouver.
- `arbre-martinez.json` : toutes les personnes, avec leur numéro Sosa (1 pour Cécile, le père de n est 2n, sa mère 2n+1), les documents (clé `actes`), les faits, les articles de journaux et les pistes.
- `recit.json` : une seule histoire suivie, en chapitres. Dans un texte, `[mots](cle)` relie un passage au fait qui porte cette `cle` : la page ouvre le fait, et le fait ramène au passage.
- Chaque fait a une `cle`, une `image`, une `legende` et, quand il y en a, un `credit` et un `credit_url`. L'image est d'abord celle de l'acte, dans `actes/`, ou de l'article, dans `journaux/`. Sinon, c'est une photo ou un dessin de `recit/`. Les photos viennent de Wikimedia Commons, avec leur auteur et leur licence. Les dessins sont faits par une intelligence artificielle et la légende le dit.
- `actes/` : les images des documents. `journaux/` : les images des articles.

Le champ `preuve` d'une personne dit d'où vient le lien : `acte` (lu dans un acte), `officiel` (fichier de l'INSEE), `famille` (dit par la famille), `recoupe` (probable, pas prouvé), `arbre` (arbre d'un amateur, non vérifié).

Chaque fait porte un degré de confiance, jugé en relisant ses documents :

- `confiance` : un pourcentage de 0 à 100, jamais 100. C'est une estimation, celle de la partie la moins sûre du fait. De 95 à 99, c'est écrit en clair dans un acte lu. De 80 à 94, un mot est difficile ou un détail vient d'un second document. De 60 à 79, c'est déduit de plusieurs documents. De 30 à 59, c'est un relevé, un arbre ou un souvenir, ou l'acte n'est pas lu. En dessous, c'est une hypothèse.
- `pourquoi` : ce qui fait monter ou baisser ce pourcentage.
- `sources` : les documents, avec `document`, `date`, `archives` (où le trouver), `lien` et `passage` (les mots lus). Un champ absent n'est pas connu ou n'a pas été relu.
- `manque` : la raison pour laquelle un document n'a pas de lien.

Les images viennent des archives départementales (la cote est dans le texte du document), de la base Léonore des Archives nationales, de Mémoire des hommes, d'Aurelia, la bibliothèque numérique d'Orléans, de Geneanet, de Google Livres et de Wikimedia Commons (le nom de l'auteur et la licence sont dans le texte). Les articles lus sur Retronews ont seulement un lien : ses conditions interdisent de reproduire l'image.

Ce dépôt est public : aucune date, adresse ni image sur une personne vivante.
