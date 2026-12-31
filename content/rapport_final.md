# Rapport final

# Corridors à faune et infrastructures humaines dans le canton de Vaud

*Nelly Ciccarelli, Géoinformatique II, Université de Lausanne, décembre 2026*

## 1. Contexte et objectif

Les animaux sauvages suisses se déplacent régulièrement au cours de leur vie, pour des raisons de nourriture, de migration, d'habitat et de reproduction. Les corridors faunistiques sont des structures construites permettant à ces animaux de se déplacer d’un milieu naturel à un autre, afin d'éviter de les isoler et leur permettre de poursuivre leurs itinéraires naturels *(OFEV, A)*.
L'évolution et le développement des infrastructures humaines, telles que les routes, voies ferrées et villes, fragmentent ces milieux. Ces structures anthropiques sont mises en place pour faciliter la vie humaine mais, à l'opposé, compliquent, voire empêchent les déplacements des animaux. 

Cette fragmentation est un enjeu national. Selon l’OFEV, la Suisse compte 304 corridors d’importance suprarégionale, dont 47 sont largement interrompus, 171 sont perturbés et seulement 86 (autrement dit 28%) sont intacts *(OFEV, A)*. Dans le canton de Vaud, une vingtaine de corridors sont coupés par des routes cantonales. On trouve plus de 1200 mammifères et oiseaux morts chaque année sur ces routes, sans compter les amphibiens et autre *(Canton de Vaud)*.

C'est pourquoi j'ai décidé de baser cette étude sur le canton de Vaud. Ses axes de transport, terres agricoles et zones urbanisées forment de grands obstacles aux espaces naturels. Le site officiel du canton de Vaud compte 29 corridors d'importance suprarégionale *(Canton de Vaud)*. Les données utilisées pour ce projet, acquise par l'OFEV en compte 31, en incluant ceux qui sont partagés avec un canton voisin *(OFEV, B)*.

**Objectifs**

Ce projet vise à mieux comprendre la répartition des corridors perturbés et quels sont les éléments anthropiques qui pourraient contribuer à leur fragmentation. Il peut aussi aider à repérer les corridors où des mesures de restauration seraient nécessaires. 

**Question de recherche**

*Dans quelle mesure la présence et la proximité des infrastructures de transport et des zones urbanisées, influencent-elles l'état des corridors faunistiques dans le canton de Vaud ?*

**Hypothèses**

• H1 : les corridors proches des infrastructures de transport et des zones urbanisées sont plus perturbés.
• H2 : les corridors plus couverts par des surfaces agricoles et urbanisées sont plus dégradés.
• H3 : les corridors intacts subissent globalement moins de pression anthropique.

**Changements depuis l'étape 1**

Les données de ce projet ont été récupéré auprès de l'OFEV, qui les classe en 3 catégories : **intact (1), perturbé (2), largement interrompu (3)**. Suite à une insuffisance de données dans le canton de Vaud (seulement 2 corridors sont largement interrompus), les données ont été classé uniquement en deux catégories : **intact (0) ou perturbé (1)**. Le modèle a de même été produit sur 4 variables explicatives (**routes, voies ferrées, zones bâties, zones agricoles**), à cause du petit nombre de corridors situés dans la zone d'étude. 

## 2. Méthodologie

### Géodonnées


| Données | Source | Accès | Utilité |
|---|---|---|---|
| Corridors (polygones) | OFEV | 26.10.2026 | Variable à expliquer (état du corridor : intact ou perturbé) |
| Routes (lignes) | OpenStreetMap, HOTOSM | 27.10.2026 | Variable explicative (axes routiers à proximité des corridors) |
| Voies ferrées (lignes) | swissTNE Base, swisstopo | 31.10.2026 | Variable explicative (voies ferrées à proximité des corridors) |
| Occupation du sol (points, grille de 100 m) | Arealstatistik, OFS | 31.10.2026 | Variables explicatives (agriculture et bâti) |
| Limites cantonales (polygones) | swissBOUNDARIES3D, swisstopo | 26.10.2026 | Habillage de la carte |

*Toutes les couches sont en EPSG:2056 (CH1903+ / LV95). Les routes (OpenStreetMap), fournies en WGS 84, ont été reprojetées.*

### Chaîne de pré-traitement

Le schéma complet se trouve en annexe. Une première version, beaucoup plus complexe, à été préparée en utilisant seulement les outils de QGIS (schéma facultatif trouvé en annexe, mais à ne pas prendre en compte pour ce projet). Les étapes suivantes sont faites dans le notebook Python : 

1. **Corridors :** sélection des 31 corridors vaudois et vérification des géométries (aucun polygone invalide)
2. **Routes et voies ferrées :** zone tampon de 100 m autour des lignes, fusion, puis intersection avec chaque corridor. Le pourcentage du corridor situé à moins de 100 m d’une route (de l’autoroute à la route tertiaire) ou d’une voie ferrée peut ainsi être calculé.
3. **Occupation du sol :** jointure spatiale entre les points et les corridors, puis leur pourcentage est calculée. J’ai utilisé les données de 2018, car le relevé 2025 est encore incomplet. 
4. **Tableau d’analyse :** un corridor par ligne, quatre variables explicatives et l’état (0 ou 1).

### Modèle 

J’ai utilisé une **régression logistique**, qui estime la probabilité qu’un corridor soit perturbé. Ce modèle simple correspond le mieux à mon projet, formé d'un nombre d'observations trop basses pour l'utilisation d'un autre modèle plus complexe. Les variables sont standardisées pour pouvoir comparer leurs effets, et les deux catégories reçoivent le même poids total, car les corridors perturbés sont presque trois fois plus nombreux (23 perturbés sur 31 corridors). 

Le modèle est évalué par validation **leave-one-out**. Cela signifie que chaque corridor est prédit par un modèle entraîné sur les 30 autres. Je le compare ensuite à un modèle naïf, qui répond "perturbé" aux 31 corridors.

### 3. Résultats

### Boîtes à moustaches (fig. 1)

La boxplot (boîte à moustaches) (fig.1) nous permet d'observer quelles variables parmi les 4, sont plus ou moins associées à la perturbation de l'état des corridors. 

```{figure} img/fig.1.png
:width: 80%
:alt: Boîtes à moustaches des quatre variables pour les corridors intacts et perturbés
 
Fig. 1 - Distribution des 4 variables selon l'état des corridors
```

Les voies ferrées montrent la différence la plus nette, avec aucun des 8 corridors intacts étant situé à moins de 100 m de celles-ci. À l'inverse, environ la moitié des corridors perturbés (12 sur 23, autrement dit 52%) sont atteints par des voies ferrées dans leur zone tampon de 100 m. La médiane passe de ~ 0% de la surface intact à ~2% chez les perturbé, avec un maximum d'environ 30%.

Les zones bâties suivent une tendance similaire, mais plus faible que celle mesurée pour les voies ferrées. La variable est absente dans quasiment tous les corridors intacts, ayant une médiane de 0 % avec une seule exception à 4,7 %. Elle est légèrement plus présente dans les corridors perturbés, avec une médiane de ~ 0.6 % et un maximum d'environ 22 %.

Pour les axes routiers et les sols agricoles, les valeurs trouvées des états perturbés et intacts sont trop similaires, ne permettant pas de distinguer clairement s'ils ont réelement un effet sur un corridor. Les médianes des routes sont d’environ 13% dans les corridors intacts et ~ 17% dans les corridors perturbés, et à ~ 60 % dans les deux états pour les zones agricoles. 

### Régression logistique et modèle naïf (fig. 2 & 3)

On compare la régression logistique au modèle naïf à l'aide de l'exactitude et du F1 macro, qui donne le même poids aux deux états.
 
| Modèle | Exactitude | F1 macro |
|---|---|---|
| Naïf (toujours « perturbé ») | 0,74 | 0,43 |
| Régression logistique | 0,58 (IC 95 % : 0,39 à 0,74) | 0,56 |
 
On observe que le modèle naïf a une meilleure exactitude, mais ne reconnaît aucun corridor intact. Ce modèle a été choisi afin de déduire si les variables sélectionnées pour ce projet apportent réelement un effet ou non. La régression logistique, en revanche, a retrouvé 6 corridors intacts sur 8, mais seulement 12 corridors perturbés sur 23. Ici, le F1 correspond à une valeur de 0 à 1 qui détermine si le modèle a bien prédit les corridors d'une catégorie comparé à leur classification réelle. La régression logistique a donc été gardée car son F1 est plus élevée que celle du modèle naïf.
 
```{figure} img/fig.2.png
:width: 55%
:alt: Matrice de confusion, 6 intacts sur 8 et 12 perturbés sur 23 bien prédits
 
Fig. 2 - Matrice de confusion (leave-one-out)
```
 
La variable ayant le plus d'influence est de loin la proximité des voies ferrées, avec un coefficient d'environ 1,4 (bâti = 0,3, agriculture = 0,2 et routes = -0,2). *(Le coefficient des routes est négatif, qui pencherait donc plus vers une prédiction intact s'il est situé dans la zone tampon de 100 m, mais sa valeur est trop proche de 0 pour en déduire un réel effet.)*
 
```{figure} img/fig.3.png
:width: 65%
:alt: Coefficients du modèle, les voies ferrées ont le plus élevé
 
Fig. 3 - Coefficients de la régression logistique
```

### Analyse des erreurs (fig. 4 et 5)

11 des 23 corridors perturbés ont été prédits intacts par le modèle car ils n'ont aucune voie ferrée à moins de 100 m. L'état perturbé de ces corridors est donc probablement associé à d'autres facteurs que les 4 utilisés  dans les modèles de ce projet. Un bon exemple de ce type d'erreur est le corridor de Lausanne, prédit intact, il est en réalité perturbé. Il n'a pas de rails à proximité, pourtant, la moitié de sa surface (50,5%) se trouve à moins de 100 m d'une route. Le trafic routier pourrait jouer un rôle dans cette perturbation. Toutefois, ce facteur n'est pas pris en compte dans cette étude.

```{figure} img/fig.4.png
:width: 100%
:alt: Deux cartes du canton de Vaud avec l'état réel et l'état prédit des corridors
 
Fig. 4 - État réel et état prédit des corridors
```
 
```{figure} img/Carte_resultats.png
:width: 100%
:alt: Carte du canton de Vaud avec les corridors bien prédits et les erreurs du modèle
 
Fig. 5 - Carte avec les résultats du modèle
```

### Réponse aux hypothèses

• **H1, partiellement soutenue :** on observe que les voies ferrées peuvent être partiellement associées à l'état des corridors faunistiques. Le bâti a une faible association a celui-ci et l'association routes-corridors ne reste pas claire.

• **H2, peu soutenue :** l'effet du bâti est faible, et les zones agricoles ne distinguent pas les deux états de corridors. On ne peux pas définitivement répondre à cette hypothèse.

• **H3, partiellement soutenue :** les corridors intacts ont moins de voies ferrées et de bâti, mais sont autant couverts de zones agricoles que les perturbés.

L’état des corridors faunistiques du canton de Vaud peut être associé principalement à la proximité des voies ferrées, mais les 4 variables sélectionnées pour cette étude ne suffisent pas pour une prédiction fiable.

### Incertitudes et limites

• **Position / mesure :** l'erreur de position des routes et des rails est de quelques mètres par rapport à la zone tampon de 100 m. L'occupation du sol, en revanche, est moins précise. (Par exemple, un corridor de 64 points a une incertitude de ~± 6 points de pourcentage.)

• **Estimation :** un intervalle de confiance convient mieux à cette étude qu'une intervalle de prédiction, car ce projet cherche à mesurer l'effet global de 4 facteurs sur l'état des corridors faunistiques. Autrement dit, l'intervalle de confiance mesure l'incertitude sur le score global et non sur un corridor précis, comme le fait l'intervalle de prédiction.

• **Visualisation :** la taille du canton de Vaud face aux petites précisions sont difficiles à équilibrer afin que la carte soit compréhensible, tout en gardant la totalité du canton. (Ex. Sur une échelle ~1:450'000, un trait de 0,2 mm ≈ 90 m sur le terrain)

Je pense que de multiples facteurs pourraient être incorporés dans cette étude afin de présenter des résultats plus cohérents et précis, tels que : le trafic, les zones industrielles, les passages à faune ou la quantité d'activité humaine. De plus, un périmètre de 100 m a été sélectionné pour observer les interactions entre corridors et infrastructures humaines, mais sa taille pourrait influencer les résultats. Enfin, une association ne prouve pas une relation de cause à effet.

### 4. Données et métadonnées

Le projet complet est disponible sur : (https://unils-my.sharepoint.com/:u:/r/personal/nelly_ciccarelli_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fnelly%5Fciccarelli%5Funil%5Fch%2FDocuments%2FGEOINFORMATIQUE%2Fciccarelli%5Fnelly%5Fprojet%2Ezip&parent=%2Fpersonal%2Fnelly%5Fciccarelli%5Funil%5Fch%2FDocuments%2FGEOINFORMATIQUE&share=cQor2gHyPWL7T44DUGyMPV3pEgUD8Yxth7mIC5Du3hdDPSRdKw)












## Annexe

```{figure} img/Geotraitements.png
:width: 100%
:alt: Schéma de la chaîne de géotraitements appliquée dans Python
 
Géotraitements appliqués dans Python (VS Code)
```
 
```{figure} img/Geotraitement_Ciccarelli_Nelly.png
:width: 100%
:alt: Schéma de la première chaîne de géotraitements préparée dans QGIS
 
Géotraitements appliqués dans QGIS (avant l'utilisation de Python, à titre indicatif)
```

## Sources

Canton de Vaud. Sites de protection de la faune sauvage et corridors à faune. Consulté le 28 octobre 2026, à l'adresse <https://www.vd.ch/environnement/biodiversite-et-paysage/sites-de-protection-de-la-faune-sauvage-et-corridors-a-faune>

Humanitarian OpenStreetMap Team. Switzerland Roads (OpenStreetMap Export) [Jeu de données]. Consulté le 27 octobre 2026, à l'adresse <https://data.humdata.org/dataset/hotosm_che_roads> 

Office fédéral de la statistique. Arealstatistik [Jeu de données]. Consulté le 31 octobre 2026, à l'adresse <https://statistik.admin.ch/fr/asset/36824946> 

Office fédéral de l’environnement. A. Corridors à faune. Consulté le 28 octobre 2026, à l'adresse <https://www.bafu.admin.ch/fr/corridors-a-faune> 

Office fédéral de l’environnement. B. Corridors faunistiques d'importance suprarégionale [Jeu de données]. Consulté le 26 octobre 2026, à l'adresse <https://data.geo.admin.ch/browser/index.html#/collections/ch.bafu.fauna-wildtierkorridor_national> 

swisstopo. swissBOUNDARIES3D [Jeu de données]. Consulté le 26 octobre 2026, à l'adresse <https://www.swisstopo.admin.ch/fr/modele-du-territoire-swissboundaries3d> 

swisstopo. swissTNE Base [Jeu de données]. Consulté le 31 octobre 2026, à l'adresse <https://www.swisstopo.admin.ch/fr/modele-du-territoire-swisstne-base> 

Anthropic. (2026). Claude (Claude Opus 5.6) [Grand modèle de langage]. <https://claude.ai> (Cet IA à été utilisé en décembre 2026 pour expliquer et me guider dans une partie du code Python, vérifier mes résultats et la correction des passages du rapport, de notebook, l'ajout des figures en code pour le site et du README.)
