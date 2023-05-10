## Présentation des membres de l'équipe

- Chloé Lallemand, Emmanuel Raviart et Benoît Courty - Assemblée Nationale (LexImpact)
- Kendrick Herzberg - Ministère de la Transition Ecologique
- Benjamin Belrhomari - DREES
- Thomas Faria - Insee
- Lucas Malherbe - Insee
- Romain Avouac - Insee
- Julien Jamme - Insee
- Raphael Ventura - Beta Gouv
- Hugo Simon- DG Fip
- Benjamin Taisne - Santé Publique France

## A quels besoins on cherche à répondre / à quel problème on cherche à apporter une solution ?

### Besoins généraux

- Diffusion de données à un niveau fin en garantissant le secret statistique, que ce soit pour le public ou les réutilisateurs
- Réutilisation de données à des fins statistiques sans possibilité de réidentifications sous contrainte de garanties de qualité statistique
- Pouvoir évaluer un arbitrage entre qualité statistique et garantie du secret, possiblement par base de données / projet

### Besoins par administration

- Assemblée Nationale : rendre accessible au public LexImpact, un modèle de micro-simulation basé sur OpenFisca, qui calcule les impôts et prestations sociales des ménages. Pour cela, il faut produire des données synthétiques et/ou anonymisées à partir des données ERFS, données source du modèle.
- MTE : ouverture du modèle Prometheus et des données (ENL / ENP) en open-data => enjeu d'anonymisation.
- DREES : INES est en open-source, mais les données sources sont en partie au CASD, en partie à l'Insee
    - enjeu de donner accès à toutes les bases sources aux utilisateurs privilégiés (chercheurs..)
    - enjeu de donner accès à INES au public => données synthétiques
    - Autre enjeu : dashboards d'aide à la décision sur données sensibles.
- DGFIP : 
    - ouverture de données en open-data => anonymisation
    - projet d'extraction de données à partir de textes, envie de passer sur une infra cloud => données synthétiques
- Insee : 
    - diffusion open-data
    - utiliser le SSP Cloud pour traiter des données partiellement sensibles
    - enjeux de formation

### Avez-vous connaissance d'autres administrations ayant ce type de besoin ?

- CASD : 
   - enjeu de reproductibilité des papiers scientifiques / open-science
   - diffusion de données à un niveau plus fin
- Santé Publique France : expérimentation sur le SSP CLoud mais données ultra sensibles
- Archives publiques : coordonnées GPS

## Cadrage des objectifs finaux

### Périmètre

- Données tabulaires : enquêtes et données administratives
- On extrait du champ les tâches préalables (ex : identification de données sensibles avant anonymisation)
- Tenir compte des données tierces, qui peuvent faciliter la ré-identification
- Enjeu à garder en tête : si multiples anonymisation/synthèse des données sources, risques de ré-identification par différenciation

### Quels objectifs on se donne à fin novembre ?

- Un outil, basé sur l'existant, qui évalue l'arbitrage quantité d'information / secret

### Peut-on définir des indicateurs de succès ? Lesquels ?

- Appliquer cet outil à des jeux de données, probablement open-data, possiblement fermées si possible, et pouvoir comparer notre métrique d'évaluation

### 

- Julien a contacté Nancy Awad, proposition de présentation de leur outil et Chloé pourrait présenter la problématique de LexImpact.
- 

### TODO:

- Entamer des démarches pour demander l'accès à l'enquête emploi
- Ecrire un mail à des chercheurs (chercheuse à l'INSA notamment)

## Etat de l'art - modules d'anonymisation (python principalement)

### Modules d'anonymisation
- Repo APHP : surtout de la pseudo et de la reconnaissance de NER
- Module pynomizer : fichier stratégie d'anonymisation, puis run en boite noire. Surtout de la suppression, remplacement par valeurs externes
> https://github.com/rwnx/pynonymizer/tree/master
- Module anonympy : pas hyper poussé mais il y a des options (bruit, PCA...)
> https://www.codeproject.com/Articles/5324569/anonympy-Data-Anonymization-with-Python
- Module sur Postgre : PostSQL. Boite noire pareil
> https://postgresql-anonymizer.readthedocs.io/en/stable/
- Ancien projet Etalab : que k-anonymat, peut être une base intéressante car même jeux de données
> https://github.com/SGMAP-AGD/anonymisation/tree/master

### Modules de contrôle d'anonymat
- Module pycanon : beaucoup de tests de k-anonymité, de l-diversité... Bon outil de contrôle
> https://pypi.org/project/pycanon/

### Autres langages (R++)
https://sdcpractice.readthedocs.io/en/latest/
https://sdctheory.readthedocs.io/en/latest/anon_methods.html#classification-of-sdc-methods

## Méthodologie proposée

### Ligne directrice
Dans un premier temps, il s'agira de rédiger un récapitulatif de ce que dit le droit en terme d'anonymisation et de secret statistique, afin de faire un état de l'art de ce qui a été fait dans la litérature en terme d'anonymisation, et de recenser les différentes méthodologies mathématiques possibles.

Dans un second temps, faire les étapes citées ci-dessous et déterminer comment automatiser la méthode d'anonymisation avec n'importe quelle donnée tabulaire en entrée.

Dans un temps simultané, réfléchir et développer un module adverse afin de tester les différentes méthodes d'anonymisation et leur pertinence. Ceci viendra de paire avec la qualité et disponibilité de jeux de données connexe, en particulier pour le critère de corrélation.

Dans un autre temps, développer la capacité de combiner NER et anonymisation. A partir de données textuelles, convertir en tabulaire et anonymiser. Il y aurait cependant une fuite d'information non contrôllée. non controlée d'une qq sorte. 


### Réflexion sur la méthodologie généralisée et généralisable

- Méthodologie possible : déterminer les variables sensibles propres au jeu de données, et les variables utiles propres à l'étude. Autrement dit, les variables target (à inclure dans le fichier final), et les variables témoins (identifiantes et quasi-identifiantes, qui seront utiles lors d'une re-nonymisiation).
- Classifier les types de variables sensibles, afin de pouvoir : 
    - Disposer de deux scénarios : celui où la variable sensible est utile à l'étude, et celui où elle ne l'est pas
    - Déterminer une technique d'anonymisation adaptée dans ces deux scénarios
    - Déterminer une certaine distance pour chacune de ces catégories de variable sensible, afin de créer une fonction générale qui évalue une lecture du compromis entre information utile et information anonyme.
- Préprocessing possible : regarder la corrélation entre les différentes variables pour en retirer les redondantes
- Réflexion sur la fonction générale d'évaluation de la lecture du compromis entre information utile et anonyme


*Exemple : répartition géographique de telle ou telle profession médicale.*
* Information utile : Localisation géographique, nature de la profession
* Information sensible : localisation géographiques, infos personnelles sur le practicien et potentiellement profession (dépend de la répartition).
* Mesure de compromis entre utile et anonyme : distribution des coordonnées gps est proche ou lointaine de la ditribution initiale? Distance géographique?

