# stock-punk

Appli de gestion du stock de Punk Noodles : quoi cuisiner, quoi commander, tout en gardant de la place libre pour cuisiner.

Site : https://fred-b2.github.io/stock-punk/

## Les 6 onglets

- **Mon stock** : tape ton stock actuel (plats prêts, intermédiaires, matières premières). Chaque ligne dit « À cuisiner », « À commander », « Surplus » ou « OK ».
- **Niveaux** : une barre par article (en % de l'objectif), qui passe en orange puis en rouge sous les seuils choisis (en % ou en unités). Le bouton « Télécharger l'image 16:9 » crée une image PNG de l'état des stocks.
- **Plan de cuisine et commande** : la liste de ce qu'il faut commander (dont l'urgence avant de cuisiner), les intermédiaires à préparer, les fournées à cuisiner, et la place prise pendant la cuisine.
- **Objectifs et analyse** : le stock cible de chaque article, calculé à partir des ventes des menus et des livraisons entreprises.
- **Historique** : un relevé par semaine, daté du dimanche (stock + ventes et livraisons des 7 derniers jours). Graphiques des ventes par semaine, de l'occupation du stock et du stock de chaque article. Un rappel s'affiche le dimanche si le relevé n'est pas fait.
- **Réglages** : capacité, jours entre deux sessions de cuisine, marge du tampon, ventes de la période. Tout se recalcule.

## Comment les objectifs sont calculés

1. Consommation par jour de chaque plat = menus vendus × composition + livraisons entreprises, divisé par la durée de la période.
2. Matières premières = de quoi cuisiner N jours (N = jours entre deux sessions), arrondi aux lots de transformation.
3. Place tampon = ce que gagnent les intermédiaires quand on les prépare (1 tomate → 6 tranches, 3 riz → 6 noodles, 1 salade → 6 feuilles) + la marge.
4. Le reste de la capacité est rempli de plats prêts, au prorata de la consommation, arrondi aux fournées.

Les chiffres saisis restent enregistrés dans le navigateur.
