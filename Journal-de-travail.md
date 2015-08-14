# Journal de travail

## 14.08.2015

Cette semaine le `SparkContext` semble tenir.

Avancement dans la présentation

## 11.08.2015

Redémarrage de l'application car le `SparkContext` a été fermé...

Début de création de la présentation pour la défense

## 21.07.2015

Redémarrage de l'application car le `SparkContext` a été fermé...

## 09.07.2015

Redémarrage de l'application sur le cluster car celui-ci a été mis à jour.

## 03.07.2015

copie des fichiers qui sont déployés sur le cluster car celui-ci va être mis à jour

## 26.06.2015

Rapport
* Corrections
* J'ai presque terminé d'apporter les corrections pour avec les feedbacks.
    * Il reste à faire : Mettre plus de texte là où il y a des figures et ajouter des mini-conclusions

**Dernier jour pour rendre le projet**

## 25.06.2015

Rapport
* J'ai reçu encore des feedbacks, il y a pas mal d'amélioration à faire d'ici demain soir :p

Je regarde si je peux rendre le site plus "beau"...

Rapport
* Corrections par rapport aux feedbacks -> OK, mais reste l'autre moitié du rapport, je vais avoir le feedback demain.
* Je dois faire le chapitre pour la régression logistique (c'est du chinois sur wikipedia...) mais il y a la version "simple" ici : https://simple.wikipedia.org/wiki/Logistic_Regression

## 24.06.2015

Il n'y a plus de "nous allons" dans le rapport.

Maintenant que les News ont des dates plus fines, nous pouvons mettre des périodes moins grandes et avec "bins" plus petit.

Création du dossier de rendu

Feedback pour les 36 premières pages du rapport
* Corrections par rapports aux feedbacks

TODO
* trop de "nous allons". faire du présent
* remplacer "une entité"
* conclusion les 90% dire qu'est-ce que c'est.
* faire une mini-conclusion à la fin de chaque section


Est-ce que ça vaut la peine que je passe un petit peu d'ajax pour automatiser le rafraichissement de la page ?

J’essaie de corriger ce dernier bug sur streaming
* Le plus simple, c'est que j'envoie tout au serveur Django et c'est lui qui regarde si ça existe déjà avant d’insérer.

En attente du feedback

## 23.06.2015

Envois des documents pour avoir un feedback.

Guide d’utilisation
* Relecture rapide

Rapport
* Première itération de relecture OK
* Deuxième itération de relecture OK

Poster OK

## 22.06.2015

TODO
* Parler des scripts
* Faire le poster (je vais faire ça demain matin).

Rapport
* Relecture
    * L'analyse de sentiments ou de sentiment ?... 
    * 52/82
* Discussion - Corrélation entre publications et état des marchés
* Conclusion

## 10.06.2015

Mise à jours du graphe pour les prédictions (vu que ce n'est plus des pourcentages)

Ajout de commentaires

Guide d'utilisation
* Un peu court, mais au moins j'en ai un.

Rapport
* Report des résultats pour le corpus multi-symboles -> OK
* Début de la relecture...

## 18.06.2015

Rapport
* Déviations
* Résumé
* Introduction

TODO
* Se serait bien que je fasse un manuel d'utilisation
* mettre les requirements
* Reporter les résultats pour le gros corpus
* finir le site
* Nettoyer le code

Pour les news, j'en ai quand même reçu de nouvelles
* C'est toujours après minuit.

## 17.06.2015

Je fais des tests dans le cluster en mode single node pour la cross-validation sur plus de symboles en même temps.

Apparemment, le streaming est toujours boiteux. Je pense que je vais finalement régler le problèmes au niveau du serveur web afin de ne pas sauvegarder les News déjà existante...

Rapport
* Discussion
* Problèmes rencontrés

TODO
* les poids plus fort en premier -> fait

Le streaming de news à l'air d'aller, mais il reste des choses étranges comme un burst de news vers minuit...

Pour les références, il serait bien de remplir manuellement les champs dans Mendeley afin d'afficher des informations pertinentes dans le rapport (car automatiquement, il affiche parfois des choses étranges).

Pour les tests, je vais quand même essayé d'en refaire avec les ~20'000 News multi-symboles, même si ça prend du temps...


## 16.06.2015

Les news sont bien sauvegardées dans l'HDFS.

Le streaming me parait douteux, il ne trouve que 9 news depuis quelques temps

TODO
* Demander s'il faut un guide utilisateur -> fait

Rapport
* Les matrices de confusions pour les 4 classes -> OK
* Report des résultats -> OK
    * Si le temps, faire avec plus de symboles
* Streaming
    * Il me faut plus de temps pour voir si ça marche. Peut-être d'ici la fin de la semaine.
    * Dans le doute, j'ai pris que pour les deux derniers jours et les résultats sont intéressants.
* 75 pages pour l'instant.

Le streaming à l'air OK maintenant. Reste encore à mettre les vrai dates des news et non pas la date d'envoi de celle-ci

## 15.06.2015

Je fais le "tri" en local pour localiser les news qui sont récentes

l'intersection fonctionne, mais le `subtract` lui ne marche pas

Le delta entre chaque streaming ne fonctionne toujours pas...

J'ai du refaire les modèles car depuis la 1.4.0 les Models ont un attribut numClasses.

Il y a quand même toujours des plantages internes à Spark durant son shuffle avec la version 1.4.0.

Copie des Corpus sur l'HDFS

Les installations sur le cluster ont été effectué.

Il y a quand même eu un crash en utilisant les 4 modèles de ML en même temps.

## 12.06.2015

La version 1.4.0 de Spark est disponible, je vais voir si règle les plantages interne à Spark.
* Pour l'instant par d'erreurs, si ça continue, je vais enfin pouvoir faire mes tests :)
* ça a marché et la VM va très bien après le job.

* On peut faire des cross-validation en python maintenant : https://github.com/apache/spark/blob/master/examples/src/main/python/ml/cross_validator.py
* doc ici : https://spark.apache.org/docs/latest/api/python/pyspark.ml.html?highlight=crossvalidator#pyspark.ml.tuning.CrossValidator
* dommage, c'est un peu tard...

Les jobs locaux spark ont planté les trois fois que j'ai lancé hier, pas de résultat pour l'instant.

Suite au crash du cluster, je dois reconfigurer et installer les choses... n'étant pas admin, je dois attendre "le courant de la semaine prochaine" pour retester...

## 11.06.2015

Rapport
* Section résultats (c'est long de tout reporter dans des tableaux)
* TODO ajouter plus de choses pour l'application

Pour l'entrainement, naïves bayes sans passer par one vs one ou one vs rest est assez rapide. Du coup pour une classification binaire cela est également beaucoup plus rapide

En laissant tourner une partie de la nuit en local, j'ai pu faire une évaluation d'un classificateur avec système de vote. Par contre la machine virtuelle a souffert...
* Erf, j'ai pas mis les poids correctement, je vais devoir recommencer ce soir...

## 10.06.2015

Pour le rendu des rapports
* Les versions électroniques suffisent !

Je fais des tests en local pour nourrir le rapport avec des résultats graphiques (changement du nombre de "split". changement de classifier et de combinaison. Matrice de confusions)
* Sur le mini-dataset (10% du total), c'est bon
* Sur le dataset complet, c'est en cours (et c'est looooong)

## 09.06.2015

Le cluster n'étant plus opérationnel jusqu’à jeudi, je fais du rapport
* 57 pages pour l'instant

TODO pour avoir des beaux résultats dans le rapport
* Matrice de confusion avec plusieurs "split".
    * Google uniquement
    * Multiples
* Prédiction pour plusieurs jours avec graphe pour voir la corrélation.



## 08.06.2015

Apparemment le driver est mort, on ne peut même plus utiliser cloudera
* J'essayerai de résoudre demain du coup...

Entretient avec M. Ghorbel
* Rapport, multiplier par la probabilité d'avoir une voiture dans l'explication probabiliste des erreurs du système de vote.

Streaming des news
* Toujours le même problème que ça n'ajoute plus rien
* J'ai l'impression que les dates ne se mettent pas à jours quand elles sont passées en paramètres de la lambda
* Les nouvelles news sont bien pris en compte dans l'application côté Spark, mais elles ne sont pas envoyé
* J'ai compris mon erreur, je faisais une intersection entre l'ancienne les anciennes news et les nouvelles. Maintenant je vais essayer de faire une soustraction.
* J'ai mis à jour la fonction de `__hash__` des news pour prendre en compte uniquement la publication textuelle, mais apparemment, ça ne suffit pas. Je vais essayer la méthode `__eq__` également.
    * j'avais mis `substract` à la place de `subtract`...
* Dans 10 minutes, on aura les résultats
    * ça ne marche toujours pas, les news ne sont pas envoyées

Performance
* Les `DataFrames` peuvent améliorer sensiblement les performances : http://databricks.com/blog/2015/02/17/introducing-dataframes-in-spark-for-large-scale-data-science.html
* https://ogirardot.wordpress.com/2015/05/29/rdds-are-the-new-bytecode-of-apache-spark/

## 05.06.2015

Rapport
* Système de vote
* Cross-validation

Amélioration de la GUI
* Si je veux faire un tableau avec tri dynamique, c'est plus difficile que je pensais...
* Je pense qu'un projet tel que https://github.com/christianbach/tablesorter serait plus adapté, je vais essayer
    * ça marche pas, je vais pas perdre trop de temps avec ça
* Je fais uniquement un tableau, mais l'affichage n'est pas très bien fait par défaut

Apparemment l'ajout de News n'a pas marché
* Google Finance n'a toujours pas bloqué les requêtes


## 04.06.2015

idée pour améliorer l'interface graphiques
* Utiliser angulasJS pour afficher des les news dans des tableaux

Exceptions `recentNews.append(News(pubDate=datetime.datetime.now(), symbole=symbole, publication=quotes[cpt], pubSource=sources[cpt], resetTime=False))`
* Je vais voir ça
* Apparemment, parfois la source n'est pas trouvé, dans ce cas je vais mettre `inconnu`

Apparemment, l'application qui stream ne fonctionne pas
* Si je fais des requêtes avec `curl` cela n'est pas bloqué par Google.

## 03.06.2015

Apparemment l'interface de cloudera fonctionne mal. Si on tente de classer les dates, celles ne sont pas bien classées.

Rapport
* Avancement dans divers chapitres
* Spark vs Hadoop pour le Word count
* One vs One
* One vs Rest
* Ajouts de références
* Le rapport fait actuellement 50 pages

Résultats pour l'application
* ça fonctionne, mais il y a quand même un petit soucis au niveau des heures.

## 02.06.2015

Je vais laisser tourner toutes la journée pour voir si on se fait embêté par Google Finance ou pas
    * Les fichiers sont également bien sauvegardé dans l'HDFS

J'ai désormais une application qui va chercher les modèles sur le serveur pour faire le streaming. ça marche !

`SubProcess.call` n'aime pas les commandes à rallonge, faut tout mettre dans une liste proprement pour que ça marche.

Faire attentions à ne pas mettre trop de modèles et de graphes. Car sinon on risque d'être bloqué par Google Finance (car trop de requêtes)

Lancement de l'application.
* J'ai actuellement plusieurs choix
    * Lancement sur le serveur web et c'est celui-ci qui va déployer les jobs sur demande
        * Problème avec cette solution : les jobs ne s'arrête jamais car ça "bug" avec `Expect`
    * Lancement sur le driver YARN, celui-ci se change de lancer les sous-process en fonction de la demande.
        * Cette solution me semble plus facile.

Projet
* Problème avec les jobs. Je ne peux pas en lancer plusieurs à la fois, je vais devoir soit revoir ma conception ou trouver une combine...
* Apparemment c'est possible, je viens d'essayer. Même si cela fait une exception.
    * http://stackoverflow.com/questions/26418322/spark-2-application-on-the-same-time

Ajout de références
* je connaissais pas scholar.google.com... c'est très pratique

## 01.06.2015

Rapport
* Lecture de papers

## 29.05.2015

Rapport
* J’essaie d'utiliser Mendeley pour gérer les références
* ça marche plutôt bien
* Ajout de références (4 pour l’instant)
* Refactoring de sections
* TODO
    * Discuter des travaux sur la poliarité des phrases/mots
    * Discuter des travaux sur la classification des textes
    * Discuter des travaux sur les aspects de machines learning
    * Discuter des travaux sur les aspect d'extraction de features

Lecture du document "Further Experiments in Sentiment Analysis of
French Movie Reviews" par Hatem Ghorbel et David Jacot.

TODO faire un chapitre expérimentation

La solution tourne sur le cluster et le site est déployé sur le serveur web de l'école.

Feedback du rapport
* Ajouter tous les travaux dans le domaine.

**problème**
* Apparemment, on ne peut pas lancer plusieurs jobs Spark en même temps...

En local, les prédictions fonctionne. Il me faut encore un manager qui va lancer plusieurs fois les jobs, pour chaque modèle et chaque graphe.

TODO parler des problèmes de contexte pour les messages, par exemple une news qui contient à la fois Oracle et Google peut-être positif pour Google mais négatif pour Oracle.

## 28.05.2015

Rapport
* Les coûts avec et sans applications distribuées
* Combien de classes

## 27.05.2015

Je souhaiterai ajouter des status aux models, mais je ne sais pas si je dois en faire quelque chose de persistant.

Pour les `timezone` de Django, j'ai cheat en faisant + 2 heures. Apparemment mettre le bon fuseau horaire dans settings.py ne suffit pas.

Problème de d'heure -> les heures sont mises à minuit

La communication du driver à Django fonctionne bien.

## 26.05.2015

Rapport
* Choix des technologies

Création d'un fichier de configuration `config.py`

Limitation Spark
* On ne peut pas faire plusieurs SparkContext dans la même "instance".

Réunion avec M. Ghorbel
* Faire un effort sur la communication
    * Vendre le travail
    * Envoyer le rapport jeudi soir

Analyse pour les communications entre Django et le driver Spark
* Ce n'est pas simple, nous allons surement devoir faire des requêtes pour savoir l'état d'une tâche
    * En cours
    * Terminé
* Le client n'a pas accès directement au driver
* Le flux devrait ressembler à ça
    1. Demander un stream à Spark
    2. Spark charge le model. S'il n'existe pas, il le crée
    3. Spark stream les news et envoi les nouvelles prédictions à Django

Correction d'un bug dans l'affichage de la prédiction

## 22.05.2015

Rapport
* chapitre features terminé

Le graphe s'affiche maintenant correctement (le temps)
* Il fallait mettre plus de valeurs
* J'utilise un autre type de graphe qui permet un meilleur affichage (image is coming)

## 21.05.2015

Tentative d'afficher des graphes avec pygal
* problème avec l'axe X, si demain je n'y arrive pas, je désinstalle pygal

Pour l'instant le site est simple : 
![site basic](https://github.com/wdroz/TM_2014-2015S2/blob/master/images/base_site.png)

Django
* Création des templates avec hiérarchies
* Affichage des modèles
* Simulation de prédictions
    * je pensais utiliser ça : http://bl.ocks.org/mbostock/3887118

## 20.05.2015

Rapport
* Features

Django
* Ajout des models pour les graphes
* Utilisation de templates

Le job Spark a encore planter.

## 19.05.2015

Job Spark toujours pas terminé (bientôt deux jours).

Rapport
* Modification du cahier des charges
    * Évaluer la performance du système à la place de précision.
    * Suppression de tâches optionnelles (car trop nombreuses).

Début de création du site web
* Création des models
* Création de la partie administration

Installation de Django (dernière version : 1.9.dev20150518164037)

UseCase pour l'interface graphique
![UseCase Django](https://github.com/wdroz/TM_2014-2015S2/blob/master/images/Django%20UseCase.png)

## 18.05.2015

Lecture du Rapport de M. Jacot

Documentation/Tutoriel Django

Discussion du rapport
* Enlever des tâches optionnelles (cahier des charges)
* Évaluer la performance du système à la place de précision (cahier des charges)
* Regarder le rapport de M. Jacot pour l'état de l'art

Discussion général
* Regarder http://doc.scrapy.org/en/latest/intro/overview.html pour l'extraction de contenu web.
* Regarder pour avoir un serveur interne he-arc.

## 15.05.2015

Interface graphique
* Je pense sérieusement à faire un site web avec Django pour les avantages suivants:
    * Possibilités à la partie sur le cluster d'envoyer des requêtes afin d'échanger des informations
    * Permet à l'utilisateur d'ajouter/supprimer des paramètres

Proposition
* au lieu d'essayer de faire un learning avec feedback la semaine prochaine, je préférerais effectuer une nouvelle conception et ajouter des données de Google Finance.
* Actuellement, le streaming reçois depuis Google Finance, mais ces données ne sont que l'introduction à la news. Je souhaite donc essayer d'entrainer sur ces données à la place / en plus des données de Reuters.

Choses étranges
* Quand je somme ma matrice de confusion, j’obtiens 3324 alors que le testset est de 3891...
```
matrix iter 1
        0       1       2       3
0       717     121     53      25      prec : 0.782751
1       86      1056    113     36      prec : 0.817971
2       59      159     787     0       prec : 0.783085
3       62      0       43      0       prec : 0.000000

matrix iter 2
        0       1       2       3
0       746     110     76      29      prec : 0.776275
1       77      1008    132     41      prec : 0.801272
2       53      124     806     0       prec : 0.819939
3       59      0       63      0       prec : 0.000000

matrix moyenne
        0       1       2       3
0       732     123     58      29      prec : 0.775964
1       78      1018    121     27      prec : 0.817598
2       53      90      479     11      prec : 0.754248
3       46      60      38      280     prec : 0.659465

```

On va clairement que la moyenne est très différente des deux autres.

En ressayant sur un mini-dataset, on peut voir que le nombre de prédictions pour la ligne '1' est plus grand que le nombre total de '1'.

```
nb news : 1488
nbTot 1488
nbVeryPos 441
nbPos 164
nbNeg 425
nbVeryNeg 458

        0       1       2       3
0		186		14		0		30	prec : 0.808696
1		17		198		6		8	prec : 0.864629
2		13		9		47		10	prec : 0.594937
3		34		5		2		165	prec : 0.800971

```

**Le problème était l'affichage des classes des news, 0 -> nbVeryNeg et 3 -> nbVeryPos**

## 13.05.2015

Rapport
* Avancement, partie état de l'art avec exemple pour la classification automatique.

ça n'a pas l'air d'aller mieux avec les `.cache()`. Je pense que c'est même pire... Cela fait une journée que le job tourne et il n'a pas encore réussi la première itération. A moins que c'est tmux qui a bloqué le job ?

Super, la seconde itération débute (pas de plantage)

## 12.05.2015

Rapport
* Avancement, partie SVM (les illustrations, ça prend du temps...)

Je vais essayer d'ajouter des .cache() par ci par là...
* ça n'a pas l'air de changer gros chose :(

résultats pour le grand dataset après 1 itérations (avec 50% pour l'entrainement et 50% pour le test)
```
        0       1       2       3                                                  
0       1811    357     158     96      prec : 0.747729
1       244     2449    314     102     prec : 0.787713
2       139     432     1980    80      prec : 0.752566
3       0       251     0       1142    prec : 0.819813

```

Avec assez d'éléments dans chaque classes les résultats ne sont pas mauvais

## 11.05.2015

Rapport
* Avancement

Tentative d'amélioration des performances:
* installation de https://github.com/fommil/netlib-java
* J'arrive pas à lui faire utiliser ça. J'ai toujours le message `WARN BLAS: Failed to load implementation from: com.github.fommil.netlib.NativeSystemBLAS`
* Je laisse tomber cette tentative...

Je vais essayer de changer des paramètres, retirer le "nio" pour le shuffle.
* ça n'a pas l'air de changer grand chose.
* en local, ça meurt systématiquement après une itération avec beaucoup de données.


Toujours autant d'erreurs avec Spark. J'ai l'impression que des données se perdent.

## 08.05.2015

Je test avec des mapPartitions
* Dans la cross-validation, lors du test, je fais un mapPartitions pour limiter l’envoie du modèle (modèle entrainé)
* J'ai divisé par deux le dataset pour tester plus rapidement
* On ne peut pas simplement mettre mapPartitions à la place de map, c'est un code différent qu'il faut effectuer car ça utilise des générateurs.
* Exemple : https://bzhangusc.wordpress.com/2014/06/19/optimize-map-performamce-with-mappartitions/
* Il y a toujours pleins d'erreurs
* le mapPartitions je l'ai mis que pour la prediction, je devrait peut-être le faire pour l'entrainement aussi. Faut que j'y réflechisse. Peut-être qu'on peut faire les deux en même temps dans une seul partition, mais dans ce cas là, je devrait revoir la conception de ces éléments.

Parfois les sockets se ferme apparemment, c'est vraiment étrange

Discussion avec M. Ghorbel
* Mettre un nom sur les métriques que l'on utilise.

Le job lancé hier est mort après la première itération. Il a du avoir une classe vide quelque part.

En local, ça ne fonctionne pas non plus avec beaucoup de données.

## 06.05.2015

Matrice de confusion -> ça peut-être intéressant d'utiliser scikt-learn pour avoir des belles images tel que ![jolie images matrice de confusion](http://scikit-learn.org/stable/_images/plot_confusion_matrix_001.png)

Rapport
* Avancement dans Machine Learning
* Ajout de nombreux chapitres à "faire plus tard"

Sur le mini-dataset (pas la moyenne...): 
```

        0       1       2       3 
0	71	2	3	7	prec : 0.855422
1	8	70	1	3	prec : 0.853659
2	8	1	24	3	prec : 0.666667
3	12	4	0	70	prec : 0.813953
```

De nouveau, les imprécisions sont là uniquement lorsque qu'une classes et sous-représenté.

Cela devient vraiment insupportable les erreurs internes de spark

Le job est mort après 12 heures, mais on a quand même eu deux résultats intéressant pour le classifier personnalisé one vs one
```
        0       1       2       3                                                                                                                                                                            
0       716     136     71      37      prec : 0.745833
1       81      973     125     40      prec : 0.798195
2       46      154     0       30      prec : 0.000000
3       0       109     0       453     prec : 0.806050

        0       1       2       3
0       716     133     40      41      prec : 0.769892
1       78      1019    109     23      prec : 0.829129
2       57      162     829     38      prec : 0.763352
3       64      0       44      0       prec : 0.000000

```

On peut voir que si une classe est très peu présente, elle obtient 0 % de juste, cela est arrivé la première fois car elle a seulement 230 éléments (classe 2) alors que d'autres ont 1000.

La seconde fois est encore pire, car la dernière classe à 108 éléments.

Idéalement, il faudrait pouvoir mélanger les données de manière à garder un équilibrage des classes.

## 05.05.2015

Rapport
* Domaines d'applications

Travail sur les matrices de confusions pour l'évaluation

Pour le One vs One, c'est long et il y a pleins d'erreurs (interne à Spark/Hadoop)
* c'est trop long, je lance en tâche de fond et je regarderai les résultats demain...

Résultats Pour NaiveBayes
```
+++=== mean confusion matrix ===+++
	0	1	2	3
0	711	40	62	128	prec : 0.753709
1	117	771	169	192	prec : 0.616504
2	67	64	740	167	prec : 0.712308
3	50	31	55	531	prec : 0.795210
```
Pour NaiveBayes
* la classe 1 (bien) est la moins bonne
* prédit souvent 3 à la place de 0
* prédit souvent 3 à la place de 2
* la classe 3 est assez equilibrée

## 04.05.2015

Rapport
* Avancement dans l'état de l'art

Utilisation d'un serveur externe pour recevoir les données
* J'ai mis le serveur Flask qui reçois les données après classification sur mon Raspberry pi chez moi.

Sauvegarde des données après le streaming
* Apparemment, cela fait des dossiers avec `SaveAsPickleFile`
* Aucun problème pour les lire avec `sc.pickleFile`

Réunion avec M. Ghorbel

Problème des données en streaming par Google finance
* Elles ne sont pas complète, ce n'est qu'un aperçu de la vrai "news".

Idée pour acquérir les news complètes.
* Parcourir le lien dans Google finance et automatiquement chercher des morceaux de texte continus.
    * Risque d'avoir des erreurs parfois, mais peut-être que ça vaut la peine.
    * Cela augmenterait le temps pour le streaming

## 30.04.2015

sauvegarde du streaming
* Il y a pleins de méthodes, mais certaines requière d'avoir les éléments avec une clé-valeur.

le streaming des news fonctionne, mais il faut que je change qqch, car trop de requêtes.
* Sinon, je peux limiter le temps pour aller chercher les news, par exemple toutes les 10 minutes

Trop de requête google avec mon streamer... heureusement que j'ai d'autre connexions externes

 ![google doesn't like me](https://github.com/wdroz/TM_2014-2015S2/blob/master/images/fail.png)

## 29.04.2015

Réflexions sur l'ajout de news
* Comment faire pour que les news s'ajoute dans un dossier sur l'HDFS ? le plus simple est de faire un job exprès pour ça, mais c'est dommage... Je préférerais faire un mini-service qui va vérifier Google Finance tous les X secondes pour ensuite ajouter des news à l'HDFS. Mais cette solution est plus difficile
* Il est possible de se passer de Spark pour les prédictions, vu que nous avons le model en "local".
* Sinon, je peux faire la recherche des news en direct puis les prédictions.
* Faut que je puisse les stocker pour ré entrainer le model si besoin.

Les prédictions par streaming sont lisible par un humain ![news lisibles](https://github.com/wdroz/TM_2014-2015S2/blob/master/images/flask%20new.png)

Amélioration du streaming
* Il y a désormais le symbole qui reste lors du traitement de la news

## 28.04.2015

Cela marche en local
![flask examples](https://github.com/wdroz/TM_2014-2015S2/blob/master/images/flask.png)

Idée pour transmettre les prédictions
* Utiliser un serveur avec Flash
* Émettre des requêtes POST pour envoyer une prédiction

## 27.04.2015

Il faut que je réfléchisse sur comment je peux garder le symbole pour chaque prédictions

Entrain de travailler sur le streaming... J'obtient des exceptions formidables!
* Apparemment, avec un traitement seulement si le rdd n'est pas vide, ça marche
```
Traceback (most recent call last):
  File "/home/wdroz/spark-1.3.1-bin-hadoop2.4/python/pyspark/streaming/util.py", line 57, in call
    r = self.func(t, *rdds)
  File "/home/wdroz/spark-1.3.1-bin-hadoop2.4/python/pyspark/streaming/dstream.py", line 155, in <lambda>
    func = lambda t, rdd: old_func(rdd)
  File "/home/wdroz/UseStreaming.py", line 56, in <lambda>
    newTRDD.foreachRDD(lambda x: sendRecord(x, dataSetMaker, myClassifierOnevsOne))
  File "/home/wdroz/UseStreaming.py", line 26, in sendRecord
    for result in res.collect():
  File "/home/wdroz/spark-1.3.1-bin-hadoop2.4/python/pyspark/rdd.py", line 713, in collect
    port = self.ctx._jvm.PythonRDD.collectAndServe(self._jrdd.rdd())
  File "/home/wdroz/spark-1.3.1-bin-hadoop2.4/python/pyspark/rdd.py", line 2288, in _jrdd
    pickled_cmd, bvars, env, includes = _prepare_for_python_RDD(self.ctx, command, self)
  File "/home/wdroz/spark-1.3.1-bin-hadoop2.4/python/pyspark/rdd.py", line 2208, in _prepare_for_python_RDD
    broadcast = sc.broadcast(pickled_command)
  File "/home/wdroz/spark-1.3.1-bin-hadoop2.4/python/pyspark/context.py", line 644, in broadcast
    return Broadcast(self, value, self._pickled_broadcast_vars)
  File "/home/wdroz/spark-1.3.1-bin-hadoop2.4/python/pyspark/broadcast.py", line 66, in __init__
    self._jbroadcast = sc._jvm.PythonRDD.readBroadcastFromFile(sc._jsc, self._path)
  File "/home/wdroz/spark-1.3.1-bin-hadoop2.4/python/lib/py4j-0.8.2.1-src.zip/py4j/java_gateway.py", line 538, in __call__
    self.target_id, self.name)
  File "/home/wdroz/spark-1.3.1-bin-hadoop2.4/python/lib/py4j-0.8.2.1-src.zip/py4j/protocol.py", line 300, in get_return_value
    format(target_id, '.', name), value)
Py4JJavaError: An error occurred while calling z:org.apache.spark.api.python.PythonRDD.readBroadcastFromFile.
: java.io.FileNotFoundException: /tmp/spark-c648c821-04f1-4889-85b1-c6c5f750712c/pyspark-81ba1621-fbea-4da9-96ff-077e5d4175f9/tmpIx75c5 (No such file or directory)
	at java.io.FileInputStream.open(Native Method)
	at java.io.FileInputStream.<init>(FileInputStream.java:146)
	at org.apache.spark.api.python.PythonBroadcast$$anonfun$writeObject$1.apply$mcJ$sp(PythonRDD.scala:848)
	at org.apache.spark.api.python.PythonBroadcast$$anonfun$writeObject$1.apply(PythonRDD.scala:847)
	at org.apache.spark.api.python.PythonBroadcast$$anonfun$writeObject$1.apply(PythonRDD.scala:847)
	at org.apache.spark.util.Utils$.tryOrIOException(Utils.scala:1153)
	at org.apache.spark.api.python.PythonBroadcast.writeObject(PythonRDD.scala:847)
	at sun.reflect.GeneratedMethodAccessor18.invoke(Unknown Source)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:606)
	at java.io.ObjectStreamClass.invokeWriteObject(ObjectStreamClass.java:988)
	at java.io.ObjectOutputStream.writeSerialData(ObjectOutputStream.java:1495)
	at java.io.ObjectOutputStream.writeOrdinaryObject(ObjectOutputStream.java:1431)
	at java.io.ObjectOutputStream.writeObject0(ObjectOutputStream.java:1177)
	at java.io.ObjectOutputStream.writeObject(ObjectOutputStream.java:347)
	at org.apache.spark.serializer.JavaSerializationStream.writeObject(JavaSerializer.scala:44)
	at org.apache.spark.serializer.SerializationStream.writeAll(Serializer.scala:110)
	at org.apache.spark.storage.BlockManager.dataSerializeStream(BlockManager.scala:1176)
	at org.apache.spark.storage.DiskStore.putIterator(DiskStore.scala:79)
	at org.apache.spark.storage.DiskStore.putArray(DiskStore.scala:64)
	at org.apache.spark.storage.BlockManager.dropFromMemory(BlockManager.scala:1028)
	at org.apache.spark.storage.MemoryStore$$anonfun$ensureFreeSpace$4.apply(MemoryStore.scala:419)
	at org.apache.spark.storage.MemoryStore$$anonfun$ensureFreeSpace$4.apply(MemoryStore.scala:408)
	at scala.collection.mutable.ResizableArray$class.foreach(ResizableArray.scala:59)
	at scala.collection.mutable.ArrayBuffer.foreach(ArrayBuffer.scala:47)
	at org.apache.spark.storage.MemoryStore.ensureFreeSpace(MemoryStore.scala:408)
	at org.apache.spark.storage.MemoryStore.tryToPut(MemoryStore.scala:331)
	at org.apache.spark.storage.MemoryStore.putBytes(MemoryStore.scala:88)
	at org.apache.spark.storage.BlockManager.doPut(BlockManager.scala:791)
	at org.apache.spark.storage.BlockManager.putBytes(BlockManager.scala:682)
	at org.apache.spark.broadcast.TorrentBroadcast$$anonfun$writeBlocks$1.apply(TorrentBroadcast.scala:103)
	at org.apache.spark.broadcast.TorrentBroadcast$$anonfun$writeBlocks$1.apply(TorrentBroadcast.scala:102)
	at scala.collection.IndexedSeqOptimized$class.foreach(IndexedSeqOptimized.scala:33)
	at scala.collection.mutable.ArrayOps$ofRef.foreach(ArrayOps.scala:108)
	at org.apache.spark.broadcast.TorrentBroadcast.writeBlocks(TorrentBroadcast.scala:102)
	at org.apache.spark.broadcast.TorrentBroadcast.<init>(TorrentBroadcast.scala:84)
	at org.apache.spark.broadcast.TorrentBroadcastFactory.newBroadcast(TorrentBroadcastFactory.scala:34)
	at org.apache.spark.broadcast.TorrentBroadcastFactory.newBroadcast(TorrentBroadcastFactory.scala:29)
	at org.apache.spark.broadcast.BroadcastManager.newBroadcast(BroadcastManager.scala:62)
	at org.apache.spark.SparkContext.broadcast(SparkContext.scala:1051)
	at org.apache.spark.api.java.JavaSparkContext.broadcast(JavaSparkContext.scala:648)
	at org.apache.spark.api.python.PythonRDD$.readBroadcastFromFile(PythonRDD.scala:399)
	at org.apache.spark.api.python.PythonRDD.readBroadcastFromFile(PythonRDD.scala)
	at sun.reflect.GeneratedMethodAccessor17.invoke(Unknown Source)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:606)
	at py4j.reflection.MethodInvoker.invoke(MethodInvoker.java:231)
	at py4j.reflection.ReflectionEngine.invoke(ReflectionEngine.java:379)
	at py4j.Gateway.invoke(Gateway.java:259)
	at py4j.commands.AbstractCommand.invokeMethod(AbstractCommand.java:133)
	at py4j.commands.CallCommand.execute(CallCommand.java:79)
	at py4j.GatewayConnection.run(GatewayConnection.java:207)
	at java.lang.Thread.run(Thread.java:745)

15/04/27 14:40:06 WARN BlockManager: Putting block broadcast_41_piece0 failed
```

Temps pour le job qui évalue différents algorithmes : 2 jours et 9 heures
```
+++=== Final Result ===+++
*** Classifier myClassifierOnevsMany ***
        max     : 0.611426
        min     : 0.600412
        mean    : 0.605544
*** Classifier myClassifierOnevsOne ***
        max     : 0.782916
        min     : 0.768993
        mean    : 0.776664
*** Classifier NaiveBayes ***
        max     : 0.721253
        min     : 0.688064
        mean    : 0.701484
best is myClassifierOnevsOne, mean prec : 0.776664
```

## 24.04.2015

Sauvegarder le modèle
* Il y a plusieurs moyen de sauvegarder le modèle, je vais essayer avec pickle.
    * **ça fonctionne ! le modèle ne fait que 128 Mo**

Apparemment le job de hier est toujours en exécution. Il y a pleins d'exceptions, mais on a les résultats pour la première itération:
```                                                                                  
*** Classifier myClassifierOnevsMany ***
        max     : 0.603399
        min     : 0.603399
        mean    : 0.603399
*** Classifier myClassifierOnevsOne ***
        max     : 0.768993
        min     : 0.768993
        mean    : 0.768993
*** Classifier NaiveBayes ***
        max     : 0.699202
        min     : 0.699202
        mean    : 0.699202
best is myClassifierOnevsOne, mean prec : 0.768993
```

Ces résultats ont eu lieu à 00:34. La seconde itération ne devrait donc pas trop tarder.

La seconde itération vient de se terminer...
```
*** Classifier myClassifierOnevsMany ***
        max     : 0.611426
        min     : 0.603399
        mean    : 0.607413
*** Classifier myClassifierOnevsOne ***
        max     : 0.775862
        min     : 0.768993
        mean    : 0.772428
*** Classifier NaiveBayes ***
        max     : 0.705353
        min     : 0.699202
        mean    : 0.702277
best is myClassifierOnevsOne, mean prec : 0.772428
```

## 23.04.2015

Nouvelles exceptions avec le changement d'algo. pour le Shuffle
```
java.nio.channels.CancelledKeyException
        at org.apache.spark.network.nio.ConnectionManager.run(ConnectionManager.scala:456)
        at org.apache.spark.network.nio.ConnectionManager$$anon$7.run(ConnectionManager.scala:191)
```

erreur de ma part
* J'avais pas mis l'instance `conf` dans le `SparkContect`...
* Cela devrait jouer maintenant, même si ça risque de prendre longtemps

Nouveaux tests avec 
```python
    conf.set('spark.shuffle.blockTransferService', 'nio')
    conf.set('spark.files.fetchTimeout', '180')
    conf.set('spark.files.overwrite', 'yes')
    conf.set('spark.akka.timeout', '180')
    conf.set('spark.task.maxFailures', '30000')
    conf.set('spark.akka.frameSize', '500')
    conf.set('spark.network.timeout', '180')
    conf.set('spark.executor.memory', '6g')
```
J'ai également retirer quelques `.cache()`
* Du coup, ça prend un temps fou


Apparemment, ça n'a pas marché, le `conf.set('spark.task.maxFailures', '30000')` est peut-être ignoré ?

## 22.04.2015

Voyons si ces options permettent de réussir, je vais avoir les résultats demain j'imagine...
```python
    conf = SparkConf()
    conf.set('spark.shuffle.blockTransferService', 'nio')
    conf.set('spark.files.fetchTimeout', '180')
    conf.set('spark.files.overwrite', 'yes')
    conf.set('spark.akka.timeout', '180')
    conf.set('spark.task.maxFailures', '30000')

```

Finalement, peut-être en modifiant la valeur de nombre d'echec autorisé, je peux faire en sort que ça fonctionne
```
 org.apache.spark.SparkException: Job aborted due to stage failure: Task 337 in stage 935.0 failed 4 times, most recent failure: Lost task 337.3 in stage 935.0 (TID 171280, cluster-06): ExecutorLostFailure (executor 6 lost)
```
Par defaut, c'est 4, mais je peux mettre 10000

J'ai ressayé avec le corpus complet, mais ça ne fonctionne pas, je suis un peut coincé...
* je vais essayé de changer des propriété au hasard.
* le problème c'est que ça "bug" uniquement sur les gros ensembles de données et donc ça prend du temps

Résultats pour le mini-corpus
* Quelques exceptions, mais le programme a pu se terminer correctement
```
*** Classifier myClassifierOnevsMany ***
        max     : 0.833333
        min     : 0.781132
        mean    : 0.807471
*** Classifier myClassifierOnevsOne ***
        max     : 0.857143
        min     : 0.796226
        mean    : 0.825064
*** Classifier NaiveBayes ***
        max     : 0.800000
        min     : 0.774510
        mean    : 0.788664
```
Les exceptions
```
15/04/21 17:24:06 WARN TaskSetManager: Lost task 6.0 in stage 12548.0 (TID 170922, cluster-06): java.io.FileNotFoundException: /yarn/nm/usercache/wdroz/appcache/application_1426520397172_0140/blockmgr-ba59
5b4f-2be5-4d60-9992-f629534b05d4/32/shuffle_6064_6_0.data (No such file or directory)

```

## 21.04.2015

Cela ne fonctionne toujours pas. Je vais essayer d'utiliser un petit dataset
* J'ai toujours des exceptions, mais j'en ai des nouvelles:
```
15/04/21 15:39:27 ERROR ContextCleaner: Error cleaning broadcast 3615
java.util.concurrent.TimeoutException: Futures timed out after [30 seconds]
```
* Apparemment cela peut se produire si une tâche prend trop de temps.
* Malgrès des exceptions, l’exécution se poursuit.

J’essaie de faire davantage de .cache()
* Apparemment, il y a encore de nombreux bug dans Spark

Vu que ça plante de toute façon quand le dataset est grand, autant prendre la dernière version : 1.3.1

Résultats
* Cela à planté après la première itération
```
[Stage 7232:==============================>                       (10 + 2) / 18]15/04/20 23:51:54 ERROR TaskResultGetter: Exception while getting task result
java.util.NoSuchElementException: key not found: 997125
        at scala.collection.MapLike$class.default(MapLike.scala:228)
        at scala.collection.AbstractMap.default(Map.scala:58)
        at scala.collection.mutable.HashMap.apply(HashMap.scala:64)
        at org.apache.spark.scheduler.TaskSetManager.handleTaskGettingResult(TaskSetManager.scala:526)
        at org.apache.spark.scheduler.TaskSchedulerImpl.handleTaskGettingResult(TaskSchedulerImpl.scala:345)
        at org.apache.spark.scheduler.TaskResultGetter$$anon$2$$anonfun$run$1.apply$mcV$sp(TaskResultGetter.scala:63)
        at org.apache.spark.scheduler.TaskResultGetter$$anon$2$$anonfun$run$1.apply(TaskResultGetter.scala:49)
        at org.apache.spark.scheduler.TaskResultGetter$$anon$2$$anonfun$run$1.apply(TaskResultGetter.scala:49)
        at org.apache.spark.util.Utils$.logUncaughtExceptions(Utils.scala:1550)
        at org.apache.spark.scheduler.TaskResultGetter$$anon$2.run(TaskResultGetter.scala:48)
        at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1145)
        at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:615)
        at java.lang.Thread.run(Thread.java:745)
Traceback (most recent call last):
  File "/home/wdroz/UseClassifier.py", line 65, in <module>
    dataClassifierEvaluator.crossvalidation()
  File "DataClassifier.py", line 166, in crossvalidation
  File "DataClassifier.py", line 78, in train
  File "/home/droz/TM_2014-2015S2/src/DataClassifierV2.py", line 49, in train
  File "/home/droz/TM_2014-2015S2/src/DataClassifierV2.py", line 159, in train
  File "/home/wdroz/spark-1.2.1-bin-hadoop2.4/python/pyspark/mllib/classification.py", line 213, in train
    return _regression_train_wrapper(train, LogisticRegressionModel, data, initialWeights)
  File "/home/wdroz/spark-1.2.1-bin-hadoop2.4/python/pyspark/mllib/regression.py", line 132, in _regression_train_wrapper
    weights, intercept = train_func(data, _convert_to_vector(initial_weights))
  File "/home/wdroz/spark-1.2.1-bin-hadoop2.4/python/pyspark/mllib/classification.py", line 211, in train
    float(tolerance))
  File "/home/wdroz/spark-1.2.1-bin-hadoop2.4/python/pyspark/mllib/common.py", line 120, in callMLlibFunc
    return callJavaFunc(sc, api, *args)
  File "/home/wdroz/spark-1.2.1-bin-hadoop2.4/python/pyspark/mllib/common.py", line 113, in callJavaFunc
    return _java2py(sc, func(*args))
  File "/home/wdroz/spark-1.2.1-bin-hadoop2.4/python/lib/py4j-0.8.2.1-src.zip/py4j/java_gateway.py", line 538, in __call__
  File "/home/wdroz/spark-1.2.1-bin-hadoop2.4/python/lib/py4j-0.8.2.1-src.zip/py4j/protocol.py", line 300, in get_return_value
py4j.protocol.Py4JJavaError15/04/20 23:51:55 WARN TaskSetManager: Lost task 11.0 in stage 7232.0 (TID 997126, cluster-04): TaskKilled (killed intentionally)
: An error occurred while calling o1787.trainLogisticRegressionModelWithLBFGS.
: org.apache.spark.SparkException: Job aborted due to stage failure: Exception while getting task result: java.util.NoSuchElementException: key not found: 997125
at org.apache.spark.scheduler.DAGScheduler.org$apache$spark$scheduler$DAGScheduler$$failJobAndIndependentStages(DAGScheduler.scala:1214)
        at org.apache.spark.scheduler.DAGScheduler$$anonfun$abortStage$1.apply(DAGScheduler.scala:1203)
        at org.apache.spark.scheduler.DAGScheduler$$anonfun$abortStage$1.apply(DAGScheduler.scala:1202)
        at scala.collection.mutable.ResizableArray$class.foreach(ResizableArray.scala:59)
        at scala.collection.mutable.ArrayBuffer.foreach(ArrayBuffer.scala:47)
        at org.apache.spark.scheduler.DAGScheduler.abortStage(DAGScheduler.scala:1202)
        at org.apache.spark.scheduler.DAGScheduler$$anonfun$handleTaskSetFailed$1.apply(DAGScheduler.scala:696)
        at org.apache.spark.scheduler.DAGScheduler$$anonfun$handleTaskSetFailed$1.apply(DAGScheduler.scala:696)
        at scala.Option.foreach(Option.scala:236)
        at org.apache.spark.scheduler.DAGScheduler.handleTaskSetFailed(DAGScheduler.scala:696)
        at org.apache.spark.scheduler.DAGSchedulerEventProcessActor$$anonfun$receive$2.applyOrElse(DAGScheduler.scala:1420)
        at akka.actor.Actor$class.aroundReceive(Actor.scala:465)
        at org.apache.spark.scheduler.DAGSchedulerEventProcessActor.aroundReceive(DAGScheduler.scala:1375)
        at akka.actor.ActorCell.receiveMessage(ActorCell.scala:516)
        at akka.actor.ActorCell.invoke(ActorCell.scala:487)
        at akka.dispatch.Mailbox.processMailbox(Mailbox.scala:238)
        at akka.dispatch.Mailbox.run(Mailbox.scala:220)
        at akka.dispatch.ForkJoinExecutorConfigurator$AkkaForkJoinTask.exec(AbstractDispatcher.scala:393)
        at scala.concurrent.forkjoin.ForkJoinTask.doExec(ForkJoinTask.java:260)
        at scala.concurrent.forkjoin.ForkJoinPool$WorkQueue.runTask(ForkJoinPool.java:1339)
        at scala.concurrent.forkjoin.ForkJoinPool.runWorker(ForkJoinPool.java:1979)
        at scala.concurrent.forkjoin.ForkJoinWorkerThread.run(ForkJoinWorkerThread.java:107)

15/04/20 23:51:55 WARN TaskSetManager: Lost task 12.0 in stage 7232.0 (TID 997127, cluster-07): TaskKilled (killed intentionally)
```
* Mais on a quand même le résultat de la première itération
```
=== Result of iteration ===                                                     
*** Classifier myClassifierOnevsMany ***
        max     : 0.753456
        min     : 0.753456
        mean    : 0.753456
*** Classifier myClassifierOnevsOne ***
        max     : 0.781874
        min     : 0.781874
        mean    : 0.781874
*** Classifier NaiveBayes ***
        max     : 0.716334
        min     : 0.716334
        mean    : 0.716334
best is myClassifierOnevsOne, mean prec : 0.781874
```

## 20.04.2015

Expérimentations
* NaiveBayes vs OnevsOne vs OnevsMany sur tout un grand dataset de ~20'000 news.
* Je laisse tourner ça la nuit sur le cluster
    * Merci `tmux`

J'ai migré en Spark 1.3 aussi sur le cluster
* Il y a quelques changements qu'il faut que j'analyse quand même dans mllib.
* Cela ne marche pas, Spark 1.3 n'est pas encore assez stable apparemment
```
`15/04/20 15:15:45 WARN TaskSetManager: Lost task 272.0 in stage 139.0 (TID 24531, cluster-06): java.io.FileNotFoundException: /yarn/nm/usercache/wdroz/appcache/application_1426520397172_0133/blockmgr-09c546df-3973-4955-8858-8d0d0b123154/25/shuffle_62_272_0.index (No such file or directory)
	at java.io.FileOutputStream.open(Native Method)
	at java.io.FileOutputStream.<init>(FileOutputStream.java:221)
	at java.io.FileOutputStream.<init>(FileOutputStream.java:171)
	at org.apache.spark.shuffle.IndexShuffleBlockManager.writeIndexFile(IndexShuffleBlockManager.scala:85)
	at org.apache.spark.shuffle.sort.SortShuffleWriter.write(SortShuffleWriter.scala:69)
	at org.apache.spark.scheduler.ShuffleMapTask.runTask(ShuffleMapTask.scala:68)
	at org.apache.spark.scheduler.ShuffleMapTask.runTask(ShuffleMapTask.scala:41)
	at org.apache.spark.scheduler.Task.run(Task.scala:64)
	at org.apache.spark.executor.Executor$TaskRunner.run(Executor.scala:203)
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1145)
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:615)
	at java.lang.Thread.run(Thread.java:745)

15/04/20 15:15:45 WARN TaskSetManager: Lost task 273.0 in stage 139.0 (TID 24534, cluster-06): java.io.FileNotFoundException: /yarn/nm/usercache/wdroz/appcache/application_1426520397172_0133/blockmgr-09c546df-3973-4955-8858-8d0d0b123154/2a/shuffle_62_273_0.data (No such file or directory)
	at java.io.FileOutputStream.open(Native Method)
	at java.io.FileOutputStream.<init>(FileOutputStream.java:221)
	at org.apache.spark.storage.DiskBlockObjectWriter.open(BlockObjectWriter.scala:130)
	at org.apache.spark.storage.DiskBlockObjectWriter.write(BlockObjectWriter.scala:201)
	at org.apache.spark.util.collection.ExternalSorter$$anonfun$writePartitionedFile$5$$anonfun$apply$2.apply(ExternalSorter.scala:754)
	at org.apache.spark.util.collection.ExternalSorter$$anonfun$writePartitionedFile$5$$anonfun$apply$2.apply(ExternalSorter.scala:753)
	at scala.collection.Iterator$class.foreach(Iterator.scala:727)
	at org.apache.spark.util.collection.ExternalSorter$IteratorForPartition.foreach(ExternalSorter.scala:818)
	at org.apache.spark.util.collection.ExternalSorter$$anonfun$writePartitionedFile$5.apply(ExternalSorter.scala:753)
	at org.apache.spark.util.collection.ExternalSorter$$anonfun$writePartitionedFile$5.apply(ExternalSorter.scala:749)
	at scala.collection.Iterator$class.foreach(Iterator.scala:727)
	at scala.collection.AbstractIterator.foreach(Iterator.scala:1157)
	at org.apache.spark.util.collection.ExternalSorter.writePartitionedFile(ExternalSorter.scala:749)
	at org.apache.spark.shuffle.sort.SortShuffleWriter.write(SortShuffleWriter.scala:68)
	at org.apache.spark.scheduler.ShuffleMapTask.runTask(ShuffleMapTask.scala:68)
	at org.apache.spark.scheduler.ShuffleMapTask.runTask(ShuffleMapTask.scala:41)
	at org.apache.spark.scheduler.Task.run(Task.scala:64)
	at org.apache.spark.executor.Executor$TaskRunner.run(Executor.scala:203)
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1145)
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:615)
	at java.lang.Thread.run(Thread.java:745)

[Stage 139:=====================================================================================================================================================>                            (295 + 2) / 352]15/04/20 15:15:45 ERROR YarnScheduler: Lost executor 2 on cluster-06: remote Akka client disassociated
15/04/20 15:15:45 WARN ReliableDeliverySupervisor: Association with remote system [akka.tcp://sparkExecutor@cluster-06:56878] has failed, address is now gated for [5000] ms. Reason is: [Disassociated].
15/04/20 15:15:45 WARN TaskSetManager: Lost task 273.2 in stage 139.0 (TID 24539, cluster-06): ExecutorLostFailure (executor 2 lost)
15/04/20 15:15:45 ERROR YarnClientSchedulerBackend: Asked to remove non-existent executor 2
[Stage 139:========================================================================================================================================================>                      (306 + -145) / 352]15/04/20 15:15:58 ERROR YarnScheduler: Lost executor 1 on cluster-04: remote Akka client disassociated
15/04/20 15:15:58 WARN ReliableDeliverySupervisor: Association with remote system [akka.tcp://sparkExecutor@cluster-04:50832] has failed, address is now gated for [5000] ms. Reason is: [Disassociated].
15/04/20 15:15:58 WARN TaskSetManager: Lost task 273.3 in stage 139.0 (TID 24552, cluster-04): ExecutorLostFailure (executor 1 lost)
15/04/20 15:15:58 ERROR TaskSetManager: Task 273 in stage 139.0 failed 4 times; aborting job
15/04/20 15:15:58 ERROR YarnClientSchedulerBackend: Asked to remove non-existent executor 1
Traceback (most recent call last):
  File "/home/wdroz/UseClassifier.py", line 65, in <module>
    dataClassifierEvaluator.crossvalidation()
  File "DataClassifier.py", line 166, in crossvalidation
  File "DataClassifier.py", line 78, in train
  File "/home/droz/TM_2014-2015S2/src/DataClassifierV2.py", line 49, in train
  File "/home/droz/TM_2014-2015S2/src/DataClassifierV2.py", line 159, in train
  File "/home/wdroz/spark-1.3.0-bin-hadoop2.4/python/pyspark/mllib/classification.py", line 303, in train
    return _regression_train_wrapper(train, SVMModel, data, initialWeights)
  File "/home/wdroz/spark-1.3.0-bin-hadoop2.4/python/pyspark/mllib/regression.py", line 137, in _regression_train_wrapper
    weights, intercept = train_func(data, _convert_to_vector(initial_weights))
  File "/home/wdroz/spark-1.3.0-bin-hadoop2.4/python/pyspark/mllib/classification.py", line 301, in train
    bool(intercept))
  File "/home/wdroz/spark-1.3.0-bin-hadoop2.4/python/pyspark/mllib/common.py", line 120, in callMLlibFunc
    return callJavaFunc(sc, api, *args)
  File "/home/wdroz/spark-1.3.0-bin-hadoop2.4/python/pyspark/mllib/common.py", line 113, in callJavaFunc
    return _java2py(sc, func(*args))
  File "/home/wdroz/spark-1.3.0-bin-hadoop2.4/python/lib/py4j-0.8.2.1-src.zip/py4j/java_gateway.py", line 538, in __call__
  File "/home/wdroz/spark-1.3.0-bin-hadoop2.4/python/lib/py4j-0.8.2.1-src.zip/py4j/protocol.py", line 300, in get_return_value
py4j.protocol.Py4JJavaError: An error occurred while calling o233.trainSVMModelWithSGD.
: org.apache.spark.SparkException: Job aborted due to stage failure: Task 273 in stage 139.0 failed 4 times, most recent failure: Lost task 273.3 in stage 139.0 (TID 24552, cluster-04): ExecutorLostFailure (executor 1 lost)
Driver stacktrace:
	at org.apache.spark.scheduler.DAGScheduler.org$apache$spark$scheduler$DAGScheduler$$failJobAndIndependentStages(DAGScheduler.scala:1203)
	at org.apache.spark.scheduler.DAGScheduler$$anonfun$abortStage$1.apply(DAGScheduler.scala:1192)
	at org.apache.spark.scheduler.DAGScheduler$$anonfun$abortStage$1.apply(DAGScheduler.scala:1191)
	at scala.collection.mutable.ResizableArray$class.foreach(ResizableArray.scala:59)
	at scala.collection.mutable.ArrayBuffer.foreach(ArrayBuffer.scala:47)
	at org.apache.spark.scheduler.DAGScheduler.abortStage(DAGScheduler.scala:1191)
	at org.apache.spark.scheduler.DAGScheduler$$anonfun$handleTaskSetFailed$1.apply(DAGScheduler.scala:693)
	at org.apache.spark.scheduler.DAGScheduler$$anonfun$handleTaskSetFailed$1.apply(DAGScheduler.scala:693)
	at scala.Option.foreach(Option.scala:236)
	at org.apache.spark.scheduler.DAGScheduler.handleTaskSetFailed(DAGScheduler.scala:693)
	at org.apache.spark.scheduler.DAGSchedulerEventProcessLoop.onReceive(DAGScheduler.scala:1393)
	at org.apache.spark.scheduler.DAGSchedulerEventProcessLoop.onReceive(DAGScheduler.scala:1354)
	at org.apache.spark.util.EventLoop$$anon$1.run(EventLoop.scala:48)

```
* Je vais essayer avec Spark 1.3.1
    * Cela bug également

La précision pour le multiclasses
* La précision ne pourra pas être excellente car la séparation des classes est arbitraire. Je décide arbitrairement qu'un delta en dessus de 1.5% est "très bien" et entre 0 et 1.5 est "bien". Alors que les features peuvent être identiques.

Implémentation d'un One vs Many

Essais en local avec la version 1.3.0 de Spark
* Apparemment il y a un bug. Quand on utilise la commande `take(n)` ils ferment le socket et donc ce n'est plus possible de communiquer...
* Sur le mini-dataset, j'ai l'impression que c'est plus rapide
* Résultats
```
+++=== Final Result ===+++
*** Classifier myClassifierOnevsMany ***
	max	: 0.827815
	min	: 0.754902
	mean	: 0.798985
*** Classifier myClassifierOnevsOne ***
	max	: 0.841060
	min	: 0.784314
	mean	: 0.818710
*** Classifier NaiveBayes ***
	max	: 0.798013
	min	: 0.750820
	mean	: 0.772272
best is myClassifierOnevsOne, mean prec : 0.818710
```
* One vs Many n'est pas si mauvais que ça finalement

Essais avec le dataset complet
* Risque de prendre la journée, voici le résultat pour la première itération : 
```
=== Result of iteration ===                                                                                                                                                                                  
*** Classifier myClassifierOnevsOne ***
	max	: 0.780430
	min	: 0.780430
	mean	: 0.780430
*** Classifier NaiveBayes ***
	max	: 0.716684
	min	: 0.716684
	mean	: 0.716684
best is myClassifierOnevsOne, mean prec : 0.780430
```

## 17.04.2015

Il y a pas mal d’exceptions dans les workers, mais ça marche quand même (C'est interne à Spark)

Expérimentations sur un minidataset un peu plus grand avec taille des vecteurs de 200'000
```
nbTot 1488                                                                  
	nbVeryPos 441
	nbPos 164
	nbNeg 425
	nbVeryNeg 458

EN LOCAL :
+++=== Final Result ===+++
*** Classifier myClassifierOnevsOne ***
	max	: 0.837931
	min	: 0.808581
	mean	: 0.820139
*** Classifier NaiveBayes ***
	max	: 0.788779
	min	: 0.762069
	mean	: 0.773971
best is myClassifierOnevsOne, mean prec : 0.820139

```

Les résultats sont toujours assez proche. Si possible, il faudrait essayer sur le grand dataset.

Expérimentations sur un minidataset avec taille des vecteurs de 200'000
```
nbTot 341
	nbVeryPos 108
	nbPos 74
	nbNeg 72
	nbVeryNeg 87

+++=== Final Result ===+++
*** Classifier myClassifierOnevsOne ***
	max	: 0.843750
	min	: 0.755556
	mean	: 0.791481
*** Classifier NaiveBayes ***
	max	: 0.781250
	min	: 0.655738
	mean	: 0.711741
best is myClassifierOnevsOne, mean prec : 0.791481


```

Expérimentations sur un minidataset avec taille des vecteurs de 20'000
```
nbTot 341
	nbVeryPos 108
	nbPos 74
	nbNeg 72
	nbVeryNeg 87

+++=== Final Result ===+++
*** Classifier myClassifierOnevsOne ***
	max	: 0.821918
	min	: 0.727273
	mean	: 0.768326
*** Classifier NaiveBayes ***
	max	: 0.753425
	min	: 0.682540
	mean	: 0.723026
best is myClassifierOnevsOne, mean prec : 0.768326
```

Bugs majeurs dans la classification
* le second entrainement écrase le précédent car c'est la même instance, je vais essayer la copie profonde.
* C'est réparé \o/

Classification One vs One
* Je ne sais pas si c'est mon algorithme, mais les résultats ne sont pas à la hauteur (25% de précision...)
```
=== Result of iteration ===
*** Classifier myClassifierOnevsOne ***
	max	: 0.223147
	min	: 0.223147
	mean	: 0.223147
*** Classifier NaiveBayes ***
	max	: 0.754371
	min	: 0.754371
	mean	: 0.754371
best is NaiveBayes, mean prec : 0.754371
```

Les résultats indiquent plutôt une erreur d’algorithme, car c'est en dessous d'aléatoire...

J'ai trouvé le problème. Si on fait des lambda dans un boucle avec une variable 'indice' ce ne sera pas la valeur qui sera donné mais une référence vu que c'est "Lazy"... j'ai donc du changer ça
```python
for i in range(self.numClasses):
    datasetOnlyX.append(dataset.filter(lambda x: x.label == i))
```
en ça
```python
for i in range(self.numClasses):
    specRdd = dataset.filter(lambda x: x.label == i)
    specRdd.cache()
    datasetOnlyX.append(specRdd)
```

ça prend beaucoup de temps pour tester le One vs One! On est obligé de sortir des salles réservé avant 17h00 et l'itération a presque terminé
* Finalement elle n'a pas eu le temps de terminé

Réunion hebdomadaire avec le professeur Ghorbel
* Pour SVM -> normaliser les TF

## 16.04.2015

Implémentation d'un one vs one pour les classificateurs binaires
* ça ralenti considérablement le processus car il dois faire K (K − 1) / 2 models (K = nombre de classes)
* Dans mon cas, j'ai 4 classes, donc ça donne 4 ( 4 - 1 ) / 2 = 6 models.
* De plus, pour chaque model, je dois convertir le dataset pour avoir des 0 et des 1.
* Tests en cours... ça m'a l'air de jouer...

Problème des tailles de vecteurs
* Une news, c'est environ un vecteur de 1000. Si on considère que 10% sont uniques par rapport aux autres, cela donne 200 éléments uniques par news.
* Il y a environ 20'000 news dans ma sélection de symboles.
* 20'000 x 200 = 4'000'000
* Si on voudrait éviter les collisions dans la fonction de hashage, on devrait mettre des tailles d'au moins 4 millions. Malheureusement, cela n'est pas possible.

Expérimentations 4 classes
* Taille des vecteurs de 200'000
```
*** Classifier NaiveBayes ***
	max	: 0.707411
	min	: 0.691967
	mean	: 0.701364
```
* Taille des vecteurs de 250'000
```
*** Classifier NaiveBayes ***
	max	: 0.722237
	min	: 0.700129
	mean	: 0.715536
best is NaiveBayes, mean prec : 0.715536
```

Extraction des News
* Optimisation de la méthode de lecture des News

Classification multi-classes
* Sur les 4 classes, les classes 0 et 3 (les extrêmes) ne sont pas assez représenté.

Idées pour faire une classification binaire avec le multiclasses
* Éliminer les features qui ne sont pas un extrême et entrainer avec les extrêmes uniquement. Comme ça on garde un classification binaire

## 15.04.2015
Absence - Protection civile

## 14.04.2015
Absence - Protection civile

## 13.04.2015

TODO
* ça va demander du boulot, mais ce serai bien de respecter les normes PEP8 pour python.

Version de Spark
* Je vais quand même essayer la dernière version pour voir

Création d'un wrapper pour les arbres de décision
* Le wrapper fonctionne, mais Spark n'a pas envie... Il me met : 
```
"It appears that you are attempting to reference SparkContext from a broadcast "
Exception: It appears that you are attempting to reference SparkContext from a broadcast variable, action, or transforamtion. SparkContext can only be used on the driver, not in code that it run on workers. For more information, see SPARK-5063
```
Alors que pour les autres, pas de problèmes

Classification binaire avec pleins de symboles
```
+++=== Final Result ===+++
*** Classifier My Classifier ***
	max	: 0.960214
	min	: 0.842160
	mean	: 0.933789
*** Classifier LogisticRegressionWithLBFGS ***
	max	: 0.848253
	min	: 0.828189
	mean	: 0.839539
*** Classifier SVMWithSGD ***
	max	: 0.617189
	min	: 0.580435
	mean	: 0.591533
best is My Classifier, mean prec : 0.933789

```
Même avec pleins de symboles, j'arrive à faire 10% de mieux avec un classifier personnalisé.

Multi-classes
* J’essaie d'implémenter une solution avec plusieurs classes. Le problème est que j'utilisais des classificateurs binaire avant. 
* On n'a que 2 algorithmes proposé pour du multi-classes : decision trees, naive Bayes


Résultats pour 4 classes avec +/- 0.3 pour délimiter et NaiveBayes: 
Pour le dataset (GOOGLE) avec : 
```
nbTot 7837
	nbVeryPos 989
	nbPos 2288
	nbNeg 3547
	nbVeryNeg 1013
*** Classifier NaiveBayes ***
	max	: 0.697027
	min	: 0.634209
	mean	: 0.670406
```
Pour le dataset avec pleins de symboles : 
```
nbTot 19511 
	nbVeryPos 1357
	nbPos 7183
	nbNeg 8959
	nbVeryNeg 2012

*** Classifier NaiveBayes ***
	max	: 0.567712
	min	: 0.553056
	mean	: 0.562241

Par contre, j'ai des exceptions étranges
Traceback (most recent call last):
  File "/home/droz/spark-1.2.1-bin-hadoop2.4/python/pyspark/daemon.py", line 162, in manager
    code = worker(sock)
  File "/home/droz/spark-1.2.1-bin-hadoop2.4/python/pyspark/daemon.py", line 64, in worker
    outfile.flush()
IOError: [Errno 32] Broken pipe
evaluatorRdd size : 3779  

```

## 10.04.2015

J'ai réécrit un cross-validateur pour comparer les algorithmes. Ainsi on compare vraiment sur les mêmes "Splits" et on ne cross-valide qu'une seule fois.

Les résultats sont assez similaire
```
+++=== Final Result ===+++
*** Classifier My Classifier ***
	max	: 1.000000
	min	: 0.895298
	mean	: 0.977504
*** Classifier LogisticRegressionWithLBFGS ***
	max	: 0.895298
	min	: 0.884591
	mean	: 0.890606
*** Classifier SVMWithSGD ***
	max	: 0.755769
	min	: 0.554481
	mean	: 0.648658
best is My Classifier, mean prec : 0.977504
```

La prochaine étape va être de créer 4 classes

Expérimentations
* En sélectionnant GOOGLE uniquement. (Taille des vecteurs : 50'000) : 
    * Mon classifier personnalisé : 
        * PrecMin : 0.875703
        * PrecMax : 1.000000
        * PrecMean : **0.973344**
        * _Résultat encourageant!_
    * LogisticRegressionWithLBFGS
        * PrecMin : 0.875244
        * PrecMax : 0.896552
        * PrecMean : **0.887742**
    * SVMWithSGD
        * PrecMin : 0.543195
        * PrecMax : 0.756516
        * PrecMean : **0.633966**
    * Le dataset pour GOOGLE est mieux réparti : 46% de positif
    
* En sélectionnant NVIDIA uniquement. (Taille des vecteurs : 50'000) : 
    * Mon classifier personnalisé : 
        * PrecMin : 0.796053 
        * PrecMax : 0.972973
        * PrecMean : **0.918500**
    * LogisticRegressionWithLBFGS
        * PrecMin : 0.783217
        * PrecMax : 0.872611
        * PrecMean : **0.820621**
    * SVMWithSGD
        * PrecMin : 0.770833
        * PrecMax : 0.869281
        * PrecMean : **0.818894**

    * Le dataset pour NVIDIA n'est pas terrible car il contient uniquement 20% de "positif"

## 09.04.2015

J'ai créer un système de vote qui permet d'avoir plusieurs classifier en un
* Le nouveau classifier est un conteneur de classifier. Chaque classifier doit être ajouté avec son poids ainsi que ces paramètres d'entrainement.
* Durant la prédiction, chaque classifier vote avec son poids. La prédiction la plus "lourde" l'emporte.

Analyse
* Il serait intéressant de faire 4 classes:
    * Très positif
    * Positif
    * Négatif
    * Très négatif

Livre intéressant "Machine Learning with Spark"
* Il y a un chapitre sur le "text processing"

Le meilleur modèle actuellement utilise Limited-memory BFGS.
* http://en.wikipedia.org/wiki/Limited-memory_BFGS

Expérimentations
* J'ai eu des exceptions avec des tailles de vecteurs de 500'000
* J'essaie avec des tailles de 300'000
    * Toujours 84%, je vais tenter des réduire ces dimensions
* Avec 50'000
    * 84%

## 08.04.2015

Expérimentations
* En cherchant sur NVIDIA : min : 0.792453, max : 0.850932, mean : 0.822806
    *  Words + ngrams(2) et ngrams(3), taille des vecteurs : 20000
* En utilisant beaucoup plus de symbole pour avoir ~20000 News, ça donne environ 84% de précision (pas terminé la cross-validation car c'est lent... . Par contre j'ai remis les vecteurs à 200000

## 07.04.2015

TODO
* Ce serait bien une évaluation de tous les algo et paramètres
* Ce livre à l'air sympa : Advanced Analytics with Spark. Je vais peut-être me l'acheter après avoir terminé celui que je suis entrain de lire

Taille d'une feature (news head et body) Words + ngrams(2) et ngrams(3) : ~1642

Expérimentations (taille des vecteurs : 200000, entête et corps des news, LogisticRegressionWithLBFGS)
* Pour le j+1
    * Words + ngrams(2) + ngrams(3) : min : 0.886378, max : 0.904853, mean : 0.895345
    * Words + ngrams(2) + ngrams(3) : min : 0.882798, max : 0.907783, mean : 0.894296
* Cette configuration est pas trop mal.
* Il y a pleins de paramètres pour LogisticRegressionWithLBFGS à tester...

Expérimentations (taille des vecteurs : 1000000, entête et corps des news, LogisticRegressionWithSGD)
* (c'est beaucoup plus lent avec 1'000'000 qu'avec 10'000
* Pour le j+1
    * Words + ngrams(2) + ngrams(3) : min : 0.589542, max : 0.713372, mean : 0.645056

Expérimentations (taille des vecteurs : 150000, entête et corps des news, LogisticRegressionWithSGD)
* Pour le j+1
    * Words + ngrams(2) + ngrams(3) : min : 0.554931, max : 0.692505, mean : 0.626932

Expérimentations (taille des vecteurs : 50000, entête et corps des news, LogisticRegressionWithSGD)
* Pour le j+1
    * Words + ngrams(2) + ngrams(3) : min : 0.549903, max : 0.661645, mean : 0.587852

Expérimentations (taille des vecteurs : 50000, entête et corps des news, SVMWithSGD)
* Pour le j+1
    * Words + ngrams(2) + ngrams(3) : min : 0.524151, max : 0.688703, mean : 0.615099

Expérimentations (taille des vecteurs : 10000, entête et corps des news, SVMWithSGD)
* Pour le j+1
    * Words + ngrams(2) + ngrams(3) : min : 0.479128, max : 0.718129, mean : 0.605220
Expérimentations (taille des vecteurs : 10000, uniquement l'entête des news, SVMWithSGD)
* Pour le j+2
    * Words + ngrams(2) : min : 0.530135, max : 0.568577, mean : 0.554391
    * Words + ngrams(2) + ngrams(3) : min : 0.555626, max : 0.582581, mean : 0.570628
* Pour le j+1
    * Words + ngrams(2) + ngrams(3) : min : 0.561224, max : 0.603437, mean : 0.585744
* Pour le j+0
    * Words + ngrams(2) + ngrams(3) : min : 0.565526, max : 0.595469, mean : 0.574583

Avec HashingTF on fait beaucoup d'opérations en moins. C'est astucieux le hashage pour créer le vecteur. J'aurais dû y penser!
* Le job prend nettement moins de temps désormais
* Moins de 10 minutes sur le cluster (que pour NVIDIA)
    * J'ai eu min : 1.000000, max : 1.000000, mean : 1.000000
    * C'est sûrement une erreur, je vais essayer de voir ça
    * Toutes les news était négatives, c'est pour ça (j'avais pas encore pris les données des marchés dans 
cette nouvelle version)
* Le vrai résultat pour Google : min : 0.521516, max : 0.580128, mean : 0.558777

Conception Spark
* On ne peut pas faire de la POO comme l'ont veut avec Spark. A Cause de la sérialisation. Il n'est pas possible parfois d'utiliser des méthodes d'objet ou des membres. Du coup il faut créer des objets indépendant le temps du map/reduce...

Réécriture dans utiliser Textblob

Plus tard, je vais sûrement remplacer les expressions régulières pour parser Google finance par Beautiful Soup : http://www.crummy.com/software/BeautifulSoup/bs4/doc/

## 06.04.2015

Livre Spark
* Il existe des moyens de créer des vecteurs comme je fais de manière beaucoup plus facile.

## 02.04.2015

Warning bizarre
* `WARN BLAS: Failed to load implementation from: com.github.fommil.netlib.NativeSystemBLAS`

Cross-validation
* Petit problème de split apparemment

Rapport
* Début
Log
* Je vais regarder comment maitriser les logs dans Spark. Pour le moment, ça inonde de message...
* Apparemment, on peut le faire en éditant un fichier de config : http://stackoverflow.com/questions/25193488/how-to-turn-off-info-logging-in-pyspark
* J'ai indiquer d'afficher les logs dans la console uniquement s'ils >= aux niveaux WARN (Warning).
    * C'est beaucoup plus agréable comme ça !

Expérimentation
* Je test avec le symbole NASDAQ:NVDA pour avoir moins de résultat que pour Google (~780 news pour NVIDIA et 10x plus pour Google)
* C'est long...
    * Surtout depuis le `ngrams(2)`
* Environ 2h pour le job en local
* Sur le cluster, plantage `java.lang.OutOfMemoryError: Java heap space`
    * J'ai retirer une directive `.cache()` on va voir comment ça évolue
    * Cela plante toujours à la seconde itération. La même erreur.
* Taille des vecteurs (ngrams(2) et les mots) : 1852
    * 1800x800(dataset)x4(float) = 5'760'000 octets. Ce n'est pas ça la raison du problème de heap
    * Je vais essayer d'utiliser d'autres algorithmes

## 01.04.2015

Expérimentation
* J'essaie de déployer ma nouvelle solution sur le cluster. Pour l'instant, ça ne marche pas
* C'est TextBlob qui n'arrive pas à charger ces Corpus.
    * Du coup, j'ai retirer TextBlob
* C'est bizarre qu'il y a pleins de tâches qui "Fail".
* Je vais faire en local en attendant...

Corpus
* Upload du Corpus des news Reuters dans l'HDFS

Gestions des news (minage)
* Je vais devoir faire la même chose que pour les features. Effectuer tout le travail du côté Spark
* Je commence par le Corpus Reuters

Vectorization
* ça marche. 100% dans Spark (ngrams(2) et les mots)

## 31.03.2015

Vectorization
* J'essaie de le faire avec des map/reduce

L'extraction de features
* J'essaie de refaire avec en utilisant le moins possible de traitements locaux

Astuce Spark
* Pour avoir un RDD unique, on peut faire `rdd.interception(rdd)`
* UPDATE : plus simple... `rdd.distinct()`

## 30.03.2015

Extraction de features - en cours
* Bigramme(2) -> OK
* Texte "Vectorisé"
* Polarité

Planning
* Première itération terminé
    * < 1 jour de retard

Streaming
* Streaming sur le cluster OK, on peut prédire un text

Stop words
* Je n'ai pas trouvé de stop words spécialement pour le sentiment analysis.
* TODO Filtrer "à la main"

Réunion
* Prochaine réunion 14 avril à Neuchâtel, salle 139

## 27.03.2015

Classifier les données
* Il est possible de sauvegarder le modèle entrainé

GUI
* Un fichier de config prend en compte les ajouts/suppressions de symboles
* On peut créer le dataset pour de vrai avec l'interface graphique

## 26.03.2015

GUI
* Commencement

Streaming
* Il est possible d'effectuer du "streaming" en créant de nouveaux fichiers dans un répertoire sur l'HDFS.
    * exemple : https://github.com/apache/spark/blob/master/examples/src/main/python/streaming/hdfs_wordcount.py

Optimisation
* Essais avec .cache()
* Terminé en 12 minutes !!
    * Est-ce que le faite qu'il y déjà fait ça avant influe la vitesse d’exécution ?
* Les résultats sont "min : 0.561661, max : 0.579610, mean : 0.571477"

## 25.03.2015

Spark
* la variable d'environnement `HOME` est mis sur `/home` au lieu de sur `/home/hadoop`. C'est un bug connu.

Cloudera
* L'interface permet d'avoir la liste des jobs
![cloudera](https://github.com/wdroz/TM_2014-2015S2/blob/master/images/cloudera.png)

Ajout du dataset sur l'HDFS
* Entrainement sur le cluster
    * En local, il avait fait 1h46. sur le cluster, il a fait 2h40
    * Il y a peut-être moyen d'optimiser avec `.cache()`.

Packaging des dépendances
* Pour l'instant, le soucis est d'utiliser TextBlob, je n'arrive pas encore trouver une solution. En local il va chercher le Corpus dans `~/data_nltk`
* J'ai résolu avec un hack : exécuter le code ci-dessous sur chaque nodes. J'ai également patcher data.py de la lib NLTK pour ajouter `/tmp` aux endroits dans lequel il cherche les Corpus
```python
os.environ['HOME'] = '/tmp'
import textblob.download_corpora
textblob.download_corpora.download_all()
```

Demande d'installation de python-numpy sur les machines du cluster de l'école.
* C'est fait

## 24.03.2015

Le déploiement automatique fais ceci
* Zip de toutes les sources python (mes sources aussi)
* Envoyer tous les zip et le "main"
* Se connecter en ssh et lancer la solution sur le cluster

Dépendances
* Spark a besoin de numpy sur les machines pour fonctionner (si on utilise mllib). Il faut donc installer ça sur tout le cluster ->  python-numpy. Contrairement aux autres modules, on ne peut pas le packager et l'envoyer

Mon script de deployement fonctionne presque, mais je n'arrive pas lancer la commande Spark à distance... ça veut pas
* J'utilise expect pour "simuler" un utilisateur et ça marche comme ça

Pour apache kafda, il n'y a rien besoin d'installer, il suffit de lancer les scripts

Réunion hebdomadaire
* Apache kafka
    * Regarder si cela est déjà installé
* TextBlob
    * Patcher la librairie pour mettre le chemin en HDFS
* Interface graphique et flux
    * Comment récupérer les données sur l'interface graphique depuis un client quelconque ?


## 20.03.2015

Réflexion
* Possibilité d'utiliser kafka pour le streaming
* Possibilité d'utiliser Spark pour la récolte des données

Code
* Ajout de commentaires

Spark
* Lecture du livre

## 19.03.2015

Classification
* J'ai mieux utiliser Spark et ça marche maintenant pour prendre tout le dataset
    * Utilisation de `sc.textFile` et `RDD.randomSplit`
* Implémentation de la cross-validation moi-même (pas pour Python dans Spark)
    * Cross-validation après 1h46 : min : 0.559343, max : 0.581796, mean : 0.571353

Cluster
* Les machines ont environ 64 Go RAM

prochaine RDV
* mardi après 9h

TODO
* Regarder les stopwords pour la recherche d'information
* Singulariser ne sert a rien si on fait lemma avant
* Deployer sur le cluster
* Regarder N-Gram(1,2)
* Tests unitaires

Spark
* Sortie de la version 1.3 -> https://spark.apache.org/releases/spark-release-1-3-0.html
* Pour le streaming, on peut désormais utiliser Kafka. Cela peut être intéressant

Mise au propre - refactoring
* Trop de quick & dirty pour tester

## 18.03.2015

Classification
* J'ai mis en place un système de classification qui utilise SVM
* Problème d'espace mémoire : "py4j.protocol.Py4JJavaError: An error occurred while calling z:org.apache.spark.api.python.PythonRDD.readRDDFromFile.
: java.lang.OutOfMemoryError: Java heap space"
* J'ai essayé plusieurs solutions, mais rien de va
    * http://apache-spark-user-list.1001560.n3.nabble.com/how-to-set-spark-executor-memory-and-heap-size-td4719.html
* Il y pourtant encore beaucoup de place dans la RAM...
* Spark c'est sympa sur le papier, mais en vrai, ce n'est pas aussi "easy" qui ça paraît.
* En trichant (lire que X features sur les 20000) ça marche
    * précision avec 80/20, sans cross-validation
        * X=500  -> it1 0.590000, it2 0.570000
        * X=1000 -> it1 0.615000
        * X=1500 -> it1 0.536667, it2 0.576667, it2 0.533333

Dataset
* J'ai réussi à me faire un dataset de 2.24 Go (que des vecteurs)
* J'ai réduit considérablement la taille en transformant en list de 1 et 0 -> 367 Mo

Fichiers
* Apparemment, il faut éviter de faire pleins de petit fichier : http://blog.cloudera.com/blog/2009/02/the-small-files-problem/
* Faut magouiller pour avoir des "iterators" en python... http://mail-archives.us.apache.org/mod_mbox/spark-user/201408.mbox/%3CCAPS2vjoU3_OWie8wTwLZFZgdP=pm_wkcvwU-hVyd3xA9J_vO8w@mail.gmail.com%3E
    * Besoin pour éviter de faire un collect() qui prend beaucoup trop de memoire

## 17.03.2015

Features
* Création de vecteurs géants (~6500), du genre ['HOW' : True, 'ARE' : False, 'YOU' : True]
* Pas assez de RAM
    * J’essaie de faire ça en local, mais c'est le même problème
    * J'ai mis ma machine virtuel de 8Go à 12Go. Cela ne suffit pas
    * Je vais revoir la conception
        * J'ai deux solutions : je sauvegarde les vecteurs dans des fichiers ou je fait l'entrainement en "live".

## 16.03.2015

Corrélation en 20 bins entre la réaction du marché j+1 normalisé (0.15->1) et la polarité
![correlation](https://github.com/wdroz/TM_2014-2015S2/blob/master/images/marketNormalizedAndPolarities.png)
Bleue -> la réaction du marché, vert -> les sentiments
* Corrélation plutôt bonne quand le message est légèrement positif
* Mauvais corrélation dans les autres cas

Voici la réaction du marché après j+1
![market react](https://github.com/wdroz/TM_2014-2015S2/blob/master/images/jplus1.png)

Bug
* Les features sur Reuters donne j+1, j+2 et j+3 au lieu de j+0, j+1, j+2
    * Dans le Corpus de Reuters, il y a l'heure, souvent genre 23h30. La date est donc plus grande que le jours du marché.
    * Corrigé, j'ai mis l'heure à minuit pour toutes les date de publication

Corrélation
* L'analyse de sentiment et l'analyse du marché(j+0) -> 0.493943
* L'analyse de sentiment et l'analyse du marché(j+1) -> 0.505475
* L'analyse de sentiment et l'analyse du marché(j+2) -> 0.469586
* Apparemment, j+1 donne le meilleur résultat. L'analyse de sentiment et la loi du marché sont corrélé dans la moiter des cas. Ce n'est pas terrible pour prédire

Google Finance
* Apparemment, on peut afficher des news très anciennes si on cherche sur un petit intervalle. Google doit apparemment brider une recherche sur un grand intervalle.
* Le nombre de requête est de 2500 par jours. Si on considère qu'on parcours un sujet pour chaque mois des dix dernière années et qu'il y a en moyenne 15 pages par mois -> 10x12x15 = 1800. On peut donc "miner" un sujet par jours si jamais

Réunion hebdomadaire
* Comparer la classification standard (textblob) à la classification perso.
    * Tenter d'augmenter cette corrélation
* Constituer un corpus où la classification de sentiment et la classification du marché sont d'accord
* Réfléchir a une approche non indépendante des données.
* On va se voir jeudi matin

## 13.03.2015

Classification
* précision de 0.634586 (mieux que aléatoire...)
* ça prend environ 30 minutes

Je vais agrandir le dataset
* J'avais fait une erreur dans la recherche dans le Corpus Reuters. J'avais oublier de rendre la comparaison insensible à la casse.
* J'ai maintenant ~20000 "news" avec mes critères de sélections : Google, Swisscom, Nestle, Novartis et NVIDIA.

La classification des 20000 news prends beaucoup de temps
* Plus de 4h, et toujours rien
* 90% d'utilisation de la RAM
* Apparemment la machine de réponds plus après ~7h00

## 12.03.2015

Extraction de features
* J'ai réussi à obtenir une analyse de sentiment sur les news. J'ai du retirer les caractères spéciaux pour que ça marche
* Faut pas que j'utilise les données des marchés comme features, seulement le texte. Les données des marchés va servir pour la classification en deux classes : "bien", "pas bien"
* Dans le guide de Spark, il n'y a pas d'exemple en Python... faut se débrouiller http://spark.apache.org/docs/1.2.0/ml-guide.html
* Qu'est-ce que je peux prendre comme features ?
* Peut-être que je peux utiliser ça http://textblob.readthedocs.org/en/dev/classifiers.html#classifiers

Essais de classification avec les outils de textblob. J'utilise la variation de l'ouverture et la fermeture 3 jours après pour savoir si c'est "pos" ou "neg" et je donne le texte au classification bayésien.
* C'est très lent...
* J'ai environ 6200 texte, j'utilise 80% pour l'entrainement et le reste pour le test
* Il consomme 0.1% de ma RAM (8 GB) supplémentaire toutes les ~5 secondes
* J'ai meilleur temps de le lancer chez moi et le laisser toute la nuit pour voir

## 11.03.2015

Cela fonctionne mieux maintenant, je vais moins de requêtes sur Google Finance. J'avais aussi un problème sur les Volumes, car ceux-ci ne sont pas toujours renseignés.

J'ai du ajouter des conditions spéciales pour les news récentes sur Google Finance car au lieux d'avoir une belle date, nous avons "11 hour ago".

Nous testons avec plusieurs symboles (NASDAQ:GOOGL et SCMN.VX)
* Ce n'est pas opti, je parcours plusieurs fois les Corpus, une fois pour chaque symbole...

Refactoring

Le code est plus clair maintenant.

Réflexion sur comment je vais stocker mes données (pour l'instant, cela est sauvegardé avec pickle)
* faire pleins de fichiers json me parait une bonne idée
    * un lien utile ici : http://stackoverflow.com/questions/28203217/how-to-load-directory-of-json-files-into-apache-spark-in-python apparemment en deux ligne c'est importer
* On peut faire la même chose en fichier pickle, mais on n'a moins de problème pour serializer. Je vais donc faire du pickle
* Les fichier pickle, Spark il n'aime pas ça... je vais essayer de faire du uuencode par dessus
** Je crois que le problème était le chemin plutôt, s'il y a des ":". Ce n'est pas compatible avec Hadoop
** C'était bien les chemins le soucis. J'utilise pickle et ça fonctionne

Je suis entrain d'extraire les features, quelques petits problème pour Textblob sur l'encodage...

## 10.03.2015

Analyse des Corpus du NIST

Je peux lire le fichier headlines-docs.csv et récupérer les informations utiles en fonction d'un symbole

Si on fait trop de requête sur Google finance, on a droit à un catcha...

Pour le moment, je fais une requête pour les informations boursières pour chaque date de news. Je vais changer ça prochainement pour ne pas envahir Google Finance de requête. Je vais tout prendre d'un coup, puis enfin faire les requêtes en local

ça a pris beaucoup de temps pour les requêtes

Python
* On ne peut pas utiliser de lambda avec Pool (pour paralléliser) en python 2...

## 09.03.2015

J'ai bien avancé sur la gestions des news
* On peut chercher les news sur Google Finance
* On peut y associer les données des marchés pour les 3 prochains jours

Structure des données itération v1:
![data structure v1](https://github.com/wdroz/TM_2014-2015S2/blob/master/images/data%20structure%20iter1.png)

interface graphique
* Kivy ou Qt ?
    * Je vais utiliser Kivy pour apprendre quelque chose de nouveau.

Entretient hebdomadaire avec M. Ghorbel
* Nous allons utiliser Google finance
* Nous allons faire une requête pour les Corpus Reuters


## 06.03.2015

Xignite
* On peut également demander pour les historiques des prix
* En utilisant GetMarketNewsDetails je pensais qu'on pouvais avoir l'heure systématiquement pour les news données par GetTopSecurityHeadlines. Mais ça ne retourne rien quand j’essaie.

## 05.03.2015

Planning
* Pour le développement, je vais d'abord faire des composants en mode "simple", puis une fois que tout fonctionne, je vais faire passer progressivement les composants en mode "élaboré".
![Le planning](https://github.com/wdroz/TM_2014-2015S2/blob/master/images/planning.png)

## 04.03.2015

Essais avec Xignite et Spark
```python
import requests
from config import _token
def getTitle():
    base_url = "http://globalcurrencies.xignite.com/"
    action = "xGlobalNews.json/GetTopSecurityHeadlines?IdentifierType=Symbol&Identifier=GOOGL&Count=10&_token="
    r = requests.get(base_url+action+_token)
    titles = []    
    for headline in r.json()['Headlines']:
        date = headline['Date']
        title = headline['Title']
        titles.append(title)
        print('[%s] %s' % (date, title))
    return titles
    
from textblob import TextBlob
import re    
from pyspark import SparkContext
sc = SparkContext()
quotes = sc.parallelize(getTitle())
dataSentencesPolarity = quotes.map(lambda x: TextBlob(re.sub('[^A-Za-z0-9 \.\']+', '',x))).map(lambda y: (str(y.upper())[:60], y.sentiment.polarity))
for quote in sorted(dataSentencesPolarity.collect(), key=lambda x: x[1], reverse=True):
    print(quote)
```
En sortie
```
[3/4/2015] How Visa Inc And Accenture Plc Are Changing Up The Pizza Delivery Game
[3/4/2015] Google Inc (GOOGL)'s Wireless Ambition Could Drive Cell Tower Stocks Higher
[3/3/2015] Google (GOOGL) Plans Low Key Entry Into Wireless Services
[3/3/2015] Netflix, Inc. May Enter China Alone, Export Chinese Content
[3/3/2015] Apple Inc. EV Making Some Automakers Flinch And Others Shrug
[3/3/2015] Apple Inc. (AAPL), Google Inc (GOOGL) Seen As Serious Competition By Auto Execs
[3/3/2015] Apple Inc. And Google Inc Score Preliminary Approval Of $415 Million No-Poach Deal
[3/3/2015] Blackberry Ltd (BBRY) Is Getting Ready To Launch New Phones Focusing On Software
[3/3/2015] Google Reveals Android Pay. So What Does It Mean For Apple?
[3/3/2015] Comcast Corporation (CMCSA) Flexing Advertising Muscles With Talks To Acquire Visible World
("GOOGLE INC GOOGL'S WIRELESS AMBITION COULD DRIVE CELL TOWER ", 0.25)
('BLACKBERRY LTD BBRY IS GETTING READY TO LAUNCH NEW PHONES FO', 0.16818181818181818)
('GOOGLE GOOGL PLANS LOW KEY ENTRY INTO WIRELESS SERVICES', 0.0)
('NETFLIX INC. MAY ENTER CHINA ALONE EXPORT CHINESE CONTENT', 0.0)
('APPLE INC. EV MAKING SOME AUTOMAKERS FLINCH AND OTHERS SHRUG', 0.0)
('APPLE INC. AND GOOGLE INC SCORE PRELIMINARY APPROVAL OF 415 ', 0.0)
('COMCAST CORPORATION CMCSA FLEXING ADVERTISING MUSCLES WITH T', 0.0)
('GOOGLE REVEALS ANDROID PAY. SO WHAT DOES IT MEAN FOR APPLE', -0.3125)
('APPLE INC. AAPL GOOGLE INC GOOGL SEEN AS SERIOUS COMPETITION', -0.3333333333333333)
('HOW VISA INC AND ACCENTURE PLC ARE CHANGING UP THE PIZZA DEL', -0.4)
```

Par contre, la polarité n'est pas très pertinante.

## 03.03.2015

Pour avoir l'heure : 
* Récupérer les news ici : https://www.xignite.com/product/company-financial-news/api/GetTopSecurityHeadlines/
* Ensuite demander les détails ici : https://www.xignite.com/product/company-financial-news/api/GetMarketNewsDetails/
* pas encore testé

Script qui utilise Xignite pour récupérer les news sur Google:
* Il n'y a pas l'air d'avoir une option pour obtenir l'heure exacte pour les news.

```python
import requests
from config import _token
base_url = "http://globalcurrencies.xignite.com/"
action = "xGlobalNews.json/GetTopSecurityHeadlines?IdentifierType=Symbol&Identifier=GOOGL&Count=10&_token="
r = requests.get(base_url+action+_token)
for headline in r.json()['Headlines']:
        date = headline['Date']
        title = headline['Title']
        print('[%s] %s' % (date, title))

```

En sortie
```
droz@ubuntu:~/python_testing$ python simpleget.py 
[3/3/2015] Comcast Corporation (CMCSA) Flexing Advertising Muscles With Talks To Acquire Visible World
[3/2/2015] Google Inc Upgraded To Buy At Merrill Lynch
[3/2/2015] Nissan Motor Co Ltd (ADR) (NSANY) Welcomes Apple Inc. (AAPL)'s Electric Car But Sees No Threat
[3/2/2015] Intel Corporation Unveils 3 New Mobile Atom Chips
[3/2/2015] 8 Reasons Bank Of America Is Upgrading Google
[3/2/2015] It's LinkedIn Corp (LNKD) Vs Google Inc (GOOGL) In Mountain View Realty War
[3/2/2015] Notable Monday Option Activity: CMG, GOOGL, STX
[3/2/2015] Why Isn't Google Able To Make Money From YouTube? Pivotal Analyst Has The Answer
[3/2/2015] Apple Inc. (AAPL)'s Watch Triggered a Compatibility Boost for Google Inc (GOOGL)'s Android
[3/2/2015] BlackBerry Ltd (BBRY) Heading for the Cloud to Get Attention from Small Businesses
```

Xignite
* D'après cette review, le prix de départ est de 2500$ annuel : https://aws.amazon.com/marketplace/pp/B00J28AKTC/ref=mkt_wir_xignite
* J'ai fait un compte free trial de 7 jours
* Prise en main
    * Il y a des exemples d'utilisation en utilisant la lib "requests" pour faire des appels aux web services.

## 02.03.2015

Analyse des données des marchés
* Google Finance
    * Permet d'avoir un historique, mais pas à l'heure prêt, seulement l'ouverture, la fermeture, le plus haut et le plus bas
    * Pour les news, pas d'informations avant 2013
* eSignal
    * Sur linux, il n'y a pas les news : http://www.esignal.com/development-tools/consolidated-data-feed-API/language_support.aspx
    * Payant
* Xignite
    * Payant, mais je n'arrive pas à trouver les prix
    * API très bien fournis : http://www.xignite.com/product/company-financial-news/api/
    * Intégration avec Python sans problème (REST ou SOAP)
    * Mon favoris pour l'instant

Réunion hebdomadaire
* TODO regarder SentiStrength
* TODO régler l'histoire des sources pour la semaine prochaine
* Ajouter une analyse des sources et utiliser une pondération en fonction
* TODO planning
* Pour l'évaluation des prédictions, faire plutôt du machine learning en utilisant le plus de features possibles.
* Cahier des charges OK

Création d'une page pour les features: [[Features]]

## 26.02.2015

Essais avec Spark
* Générer un dictionnaire de mots de taille N facilement
```python
from pyspark import SparkContext

def createCartesian(baseRDD, nbChars):
    if(nbChars <= 1):
        return baseRDD
    else:
        return baseRDD.cartesian(createCartesian(baseRDD, nbChars-1)).map(lambda x: ''.join(x))

sc = SparkContext()
charsPossible = [x for x in 'qwertzuiopasdfghjklyxcvbnm1234567890']

baseRDD = sc.parallelize(charsPossible)
maxChars = 4
unionRDD = createCartesian(baseRDD, maxChars)
unionRDD.saveAsTextFile('results_dico')
```

En sortie, c'est bien unique et toutes les combinaisons sont présentes (uniquement celles d'une longueur défini)
```
droz@ubuntu:~/python_testing/results_dico$ ls
part-00000  part-00016  part-00032  part-00048  part-00064  part-00080  part-00096  part-00112  part-00128  part-00144  part-00160  part-00176  part-00192  part-00208  part-00224  part-00240  _SUCCESS
part-00001  part-00017  part-00033  part-00049  part-00065  part-00081  part-00097  part-00113  part-00129  part-00145  part-00161  part-00177  part-00193  part-00209  part-00225  part-00241
part-00002  part-00018  part-00034  part-00050  part-00066  part-00082  part-00098  part-00114  part-00130  part-00146  part-00162  part-00178  part-00194  part-00210  part-00226  part-00242
part-00003  part-00019  part-00035  part-00051  part-00067  part-00083  part-00099  part-00115  part-00131  part-00147  part-00163  part-00179  part-00195  part-00211  part-00227  part-00243
part-00004  part-00020  part-00036  part-00052  part-00068  part-00084  part-00100  part-00116  part-00132  part-00148  part-00164  part-00180  part-00196  part-00212  part-00228  part-00244
part-00005  part-00021  part-00037  part-00053  part-00069  part-00085  part-00101  part-00117  part-00133  part-00149  part-00165  part-00181  part-00197  part-00213  part-00229  part-00245
part-00006  part-00022  part-00038  part-00054  part-00070  part-00086  part-00102  part-00118  part-00134  part-00150  part-00166  part-00182  part-00198  part-00214  part-00230  part-00246
part-00007  part-00023  part-00039  part-00055  part-00071  part-00087  part-00103  part-00119  part-00135  part-00151  part-00167  part-00183  part-00199  part-00215  part-00231  part-00247
part-00008  part-00024  part-00040  part-00056  part-00072  part-00088  part-00104  part-00120  part-00136  part-00152  part-00168  part-00184  part-00200  part-00216  part-00232  part-00248
part-00009  part-00025  part-00041  part-00057  part-00073  part-00089  part-00105  part-00121  part-00137  part-00153  part-00169  part-00185  part-00201  part-00217  part-00233  part-00249
part-00010  part-00026  part-00042  part-00058  part-00074  part-00090  part-00106  part-00122  part-00138  part-00154  part-00170  part-00186  part-00202  part-00218  part-00234  part-00250
part-00011  part-00027  part-00043  part-00059  part-00075  part-00091  part-00107  part-00123  part-00139  part-00155  part-00171  part-00187  part-00203  part-00219  part-00235  part-00251
part-00012  part-00028  part-00044  part-00060  part-00076  part-00092  part-00108  part-00124  part-00140  part-00156  part-00172  part-00188  part-00204  part-00220  part-00236  part-00252
part-00013  part-00029  part-00045  part-00061  part-00077  part-00093  part-00109  part-00125  part-00141  part-00157  part-00173  part-00189  part-00205  part-00221  part-00237  part-00253
part-00014  part-00030  part-00046  part-00062  part-00078  part-00094  part-00110  part-00126  part-00142  part-00158  part-00174  part-00190  part-00206  part-00222  part-00238  part-00254
part-00015  part-00031  part-00047  part-00063  part-00079  part-00095  part-00111  part-00127  part-00143  part-00159  part-00175  part-00191  part-00207  part-00223  part-00239  part-00255
droz@ubuntu:~/python_testing/results_dico$ cat part-00* | grep 1234
1234
droz@ubuntu:~/python_testing/results_dico$ cat part-00* | grep nerd
nerd
droz@ubuntu:~/python_testing/results_dico$ 
```

Dans le même genre mais plus utile, on crée un système de recherche de Sha256 inverse:
```python
from pyspark import SparkContext
import hashlib

def createCartesian(baseRDD, nbChars):
    if(nbChars <= 1):
        return baseRDD
    else:
        return baseRDD.cartesian(createCartesian(baseRDD, nbChars-1)).map(lambda x: ''.join(x))

sc = SparkContext()
charsPossible = [x for x in 'qwertzuiopasdfghjklyxcvbnm1234567890']
# 92f473809e5979a7da2b7f52771b3a9e3d7105dcb0f24ae333c5bf279b863d73 is hash for 'spark'
baseRDD = sc.parallelize(charsPossible)
maxChars = 5
unionRDD = createCartesian(baseRDD, maxChars)
rddSha256 = unionRDD.map(lambda x: (hashlib.sha256(x).hexdigest(), x))
secretHash = '92f473809e5979a7da2b7f52771b3a9e3d7105dcb0f24ae333c5bf279b863d73'
res = rddSha256.filter(lambda x: x[0] == secretHash).collect()
print(res)
```

Le programme retourne bien après 1 minutes (pour 5 caractères):
> [('92f473809e5979a7da2b7f52771b3a9e3d7105dcb0f24ae333c5bf279b863d73', 'spark')]

Avec 6 caractères sur le cluster et sur ma machine, j'attends de voir qui est le plus rapide...
* ma machine a gagné avec 22 minutes
* le cluster fait 33 minutes
* J'imagine que le cluster passe beaucoup de temps à envoyer/recevoir des données, ça dois être la raison de cette différence. Je n'ai pas trouver beaucoup d'information sur ce phénomène.

Site avec pleins d'exemples d'utilisation avancé de Spark en scala : http://homepage.cs.latrobe.edu.au/zhe/ZhenHeSparkRDDAPIExamples.html

Lecture du paper sentiment analysis using automatically labeled financial news par Michel Généreux et al.

Réflexion
* Très peu d'analyse sur les conséquences le jours même ou la news est publié. Beaucoup ne font que ouverture et fermeture.
* Il est plus intéressant de créer un corpus vraiment négatif et vraiment positif, d'après plusieurs paper.

Création du premier draft du cahier des charges

Avancement dans la lecture du livre "Learning Spark" par Holden Karau, Andy Konwinski, Patrick Wendell & Matei Zaharia
* 25%
* Il est important d'utiliser les fonctions d'agrégations quand cela est possible. Le gain de performance est important

## 25.02.2015

Acquisition du paper cité dans la thèse : sentiment analysis using automatically labeled financial news par Michel Généreux et al.

Python et Spark
* Je n'ai pas trouvé dans la roadmap de date pour le streaming complet avec python

Suivant les résultats obtenus, ça aurait été intéressant d'utiliser une plateforme de trading automatique, mais il cela dépasse le cadre de ce travail.

Renseignement sur les Trading cost
* Apparemment, ils sont moindre pour le e-trading
** http://www.quickmba.com/finance/invest/tradecost/

Lecture terminé de la thèse : Sentiment Analysis in Fiancial News par Pablo Daniel Azar
* Apparemment, la possibilité d'obtenir un "Abnormal Return" n'est pas possible avec des news accessible publiquement.
* Les "Trading Costs" ne sont pas clair pour moi

## 24.02.2015

Utiliser plusieurs fichiers python avec Spark, exemple simple:
main.py
```python
from pyspark import SparkContext

if __name__ == '__main__':
        sc = SparkContext()
        sc.addPyFile('modulea.py')
        from modulea import mySquare
        data = [1,2,3,4,5,6,7,8,9]
        listOfSquare = sc.parallelize(data).map(mySquare).collect()
        for v in listOfSquare:
                print(v)

```

modulea.py
```python
def mySquare(x):
        return x*x                        
```

Pour envoyer, rien de spécial : 
> ~/spark-1.2.1-bin-hadoop2.4/bin/spark-submit --deploy-mode client --master yarn-client /home/wdroz/python_testing_cluster/main.py 

TextBlob
* ça ne va pas être facile de deployer ça sur le cluster YARN. TextBlob nécessaire un dossier avec les Corpus. Il est possible de modifier cette valeur en modifiant la variable d’environnement NLTK_DATA.
* Peut-être faire un partage NFS sur le cluster ?

Lecture en cours de la thèse : Sentiment Analysis in Fiancial News par Pablo Daniel Azar
* Page 48/68

Base de donnée qui peut-être intéressante : http://trec.nist.gov/data/reuters/reuters.html

Lecture du paper : Sentiment Analysis to Predict Bombay Stock Exchange Using ANN

Version python avec Streaming ok: https://github.com/wdroz/TM_2014-2015S2/blob/master/essais/twitterTestStreaming.py
* En passant par les sockets, ça fonctionne facilement
* Je n'arrive pas encore à terminer proprement l'application

Pour la librarie Twitter : https://github.com/ckoepp/TwitterSearch
* Il est nécessaire de créer des tokens avec un compte Twitter

## 23.02.2015

Version python avec Streaming en cours : https://github.com/wdroz/TM_2014-2015S2/blob/master/essais/twitterTestStreaming.py

Lectures des papers envoyé par M. Ghorbel -> Demain

Version Python avec Analyse des tweets
* En cherchant sur des mots clés, il n'est pas possible d'avoir des tweets de plus d'une semaine
* En cherchant sur un utilisateur, il n'y a pas cette limite

```python
# coding=utf-8
from textblob import TextBlob
import re

from TwitterSearch import *
quotes = []
try:
    tso = TwitterSearchOrder()
    tso.set_keywords(['Swissquote'])
    tso.set_language('en')
    tso.set_include_entities(False)
    ts = TwitterSearch(
        consumer_key = 'xxxx',
        consumer_secret = 'yyyy',
        access_token = 'aaaa',
        access_token_secret = 'bbbb'
    )
    for tweet in ts.search_tweets_iterable(tso):
        print( '@%s tweeted: %s' % ( tweet['user']['screen_name'], tweet['text'] ) )
        quotes.append(tweet['text'])
except TwitterSearchException as e:
    print(e)

from pyspark import SparkContext
sc = SparkContext()
dataSentencesPolarity = sc.parallelize(quotes).map(lambda x: TextBlob(re.sub('[^A-Za-z0-9 \.\']+', '',x))).map(lambda y: (str(y.upper())[:60], y.sentiment.polarity))
for k,v in sorted(dataSentencesPolarity.collect(), key=lambda x: x[1], reverse=True):
    print('KEY : %s..., \tPOLARITY : %s' % (k,v))
```

En sortie
```
KEY : STPFOREX BROKER SWISSQUOTE BEST STP FOREX BROKER HTTPT.COUQY..., 	POLARITY : 1.0
KEY : .SWISSQUOTEEN .SWISSQUOTEAR WE HOPE YOU'LL SECURE GREAT FORE..., 	POLARITY : 0.6
KEY : I JUST LIKED SWISSQUOTE HOLOGRAM  MAKING OF ON VIMEO HTTPST...., 	POLARITY : 0.6
KEY : RISK SENTIMENT IMPROVES PUSHING OIL AMP GOLD HIGHER HTTPT.CO..., 	POLARITY : 0.25
KEY : FOMC MINUTES DOVISH AMP ECB CAUTIOUS WITH CAPITAL THE USD CA..., 	POLARITY : 0.2
KEY : SWISSQUOTEEN DON'T MISS HTTPT.COZEZWGKCSWF ON 2829 APRIL IN ..., 	POLARITY : 0.164285714286
KEY : MARKETS WAITING ON GREEK REFORMS PROPOSAL EQUITY MARKETS ARE..., 	POLARITY : 0.125
KEY : RISK SENTIMENT IMPROVES PUSHING OIL AMP GOLD HIGHER ONLY THE..., 	POLARITY : 0.125
KEY : GREEK DEAL FACES IMPLEMENTATION RISK EURUSD LOWER ON FEBRUAR..., 	POLARITY : 0.0
KEY : GREEK DEAL FACES IMPLEMENTATION RISK EURUSD LOWER HTTPT.COOS..., 	POLARITY : 0.0
KEY : SWISSQUOTE DAILY TECHNICAL REPORT  SWISSQUOTERESEARCHEFDC33B..., 	POLARITY : 0.0
KEY : PARTENARIAT UNITED  SWISSQUOTE  SITE INTERNET OFFICIEL DE MA..., 	POLARITY : 0.0
KEY : FOREX DAILY SNAPSHOT GREEK PLAN A TROJAN HORSE HTTPT.COZAIUL..., 	POLARITY : 0.0
KEY : GREEK PLAN A TROJAN HORSE BERLIN REJECTS THE GREEK FORMAL RE..., 	POLARITY : 0.0
KEY : FOREX DAILY SNAPSHOT FOMC MINUTES DOVISH AMP ECB CAUTIOUS WI..., 	POLARITY : 0.0
KEY : RT SHORENAJEJEIA HTTPT.COEYZMVOMBHQNOW IN SLOVAKSLOVAK FOREX..., 	POLARITY : 0.0
KEY : HTTPT.COEYZMVOMBHQNOW IN SLOVAKSLOVAK FOREX EXPO EURO WORLD ..., 	POLARITY : 0.0
KEY : RT SWISSQUOTEEN GREECE SUBMITS LOAN EXTENSION REQUEST HEADLI..., 	POLARITY : 0.0
KEY : GREECE SUBMITS LOAN EXTENSION REQUEST HEADLINES INDICATES TH..., 	POLARITY : 0.0
KEY : SWISSQUOTE DAILY TECHNICAL REPORT HTTPT.CONJGBPGU990..., 	POLARITY : 0.0
KEY : FOREX DAILY SNAPSHOT USD STRONGER AS GREEK OPTIMISM WANES HT..., 	POLARITY : 0.0
KEY : RT INDIANEWS MANCHESTER UNITED SIGN SWISSQUOTE AS FOREX TRAD..., 	POLARITY : 0.0
KEY : USD STRONGER AS GREEK OPTIMISM WANES FOREX MARKETS REMAIN FO..., 	POLARITY : 0.0
KEY : RT SWISSQUOTEEN BREAKING NEWS GREECE TO PRESENT PROPOSAL AT ..., 	POLARITY : 0.0
KEY : BREAKING NEWS GREECE TO PRESENT PROPOSAL AT THE TIME OF PUBL..., 	POLARITY : 0.0
KEY : SWISSQUOTE DAILY TECHNICAL REPORT HTTPT.CORQFIRQTTIX..., 	POLARITY : 0.0
KEY : UPDATE 1MAN UTD SIGN SWISSQUOTE AS FOREX TRADING SPONSOR  RE..., 	POLARITY : 0.0
KEY : RISK OF GREXIT RISES SUBSTANTIALLY AS TALKS STALL THE CURREN..., 	POLARITY : 0.0
KEY : RT FOREXBROKING RISK OF GREXIT RISES SUBSTANTIALLY AS TALKS ..., 	POLARITY : 0.0
KEY : RT FOREXBROKING RISK OF GREXIT RISES SUBSTANTIALLY AS TALKS ..., 	POLARITY : 0.0
KEY : RISK OF GREXIT RISES SUBSTANTIALLY AS TALKS STALL HTTPT.COM3..., 	POLARITY : 0.0
KEY : SWISSQUOTE DAILY TECHNICAL REPORT HTTPT.COATMALG7NGX..., 	POLARITY : 0.0
KEY : FOREX DAILY SNAPSHOT FX TRADERS FOCUS ON EUROGROUP HTTPT.COY..., 	POLARITY : 0.0
KEY : RT SWISSQUOTENEWS JOBS WE ARE LOOKING FOR A MARKET ANALYST T..., 	POLARITY : 0.0
KEY : RT ACEMAXX EURCHF 1.062335 6 MONTH CHART SWISSQUOTE HTTPT.CO..., 	POLARITY : 0.0
KEY : EURCHF 1.062335 6 MONTH CHART SWISSQUOTE HTTPT.COCGDGLF5RGV..., 	POLARITY : 0.0
KEY : SALVAROS WE DO NOT OFFER SPANISH LANGUAGE ON OUR TRADING WEB..., 	POLARITY : 0.0
KEY : RT SWISSQUOTENEWS JOBS WE ARE LOOKING FOR A MARKET ANALYST T..., 	POLARITY : 0.0
KEY : JOBS WE ARE LOOKING FOR A MARKET ANALYST TO JOIN SWISSQUOTE ..., 	POLARITY : 0.0
KEY : SWISSQUOTE DAILY TECHNICAL REPORT HTTPT.COO4LA5ZEPQG..., 	POLARITY : 0.0
KEY : RT SWISSQUOTEEN FX TRADERS FOCUS ON EUROGROUP FOREX MARKETS ..., 	POLARITY : 0.0
KEY : FX TRADERS FOCUS ON EUROGROUP FOREX MARKETS REMAINS OPTIMIST..., 	POLARITY : 0.0
KEY : RT FOREXNEWSCAST EURUSD GETS SET AHEAD OF GREEK BAILOUT NEGO..., 	POLARITY : 0.0
KEY : SWISSQUOTE SPONSERT MANCHESTER UNITED  BILANZ.CH  HTTPT.CO6G..., 	POLARITY : 0.0
KEY : FOREX DAILY SNAPSHOT FX FOCUSED ON GREECE RBA LESS DOVISH HT..., 	POLARITY : -0.0833333333333
KEY : FX FOCUSED ON GREECE RBA LESS DOVISH WITH NO REAL PROGRESS O..., 	POLARITY : -0.0888888888889
KEY : EURUSD WEAK ON REJECTED PROPOSAL AS WIDELY REPORTED GERMANY ..., 	POLARITY : -0.158333333333
```

Python et Spark
* Pas de cluster mode
* Le streaming est assez limité : http://spark.apache.org/docs/1.2.0/streaming-programming-guide.html
** Pour Twitter, il y a pleins de libs existantes : https://dev.twitter.com/overview/api/twitter-libraries

Tests du Cluster Yarn
* Possible de déployer en mode client uniquement depuis python...
* Article très intéressant pour la différence avec Yarn-client et Yarn-cluster
** http://blog.cloudera.com/blog/2014/05/apache-spark-resource-management-and-yarn-app-models/
* wdroz@cluster-02:~$ spark-1.2.1-bin-hadoop2.4/bin/spark-submit --deploy-mode client --master yarn-client /home/wdroz/python_testing/dnsResolveWirhSpark.py
* Il est nécessaire d'ajouter ces deux lignes dans .bashrc
```bash
export HADOOP_CONF_DIR=/etc/hadoop/conf
export YARN_CONF_DIR=/etc/hadoop/conf
```

Les solutions payantes/gratuites:
* http://www.esignal.com
** Il faut une carte de crédit, même pour les 30 premiers jours gratuits
** Entre 30-60$ par mois, avec des frais d'activation
* Twitter
** Beaucoup de messages, pas évident sa savoir qui suivre
* API Bloomberg
** Possible d'utiliser pleins de langages
** Pas réussi à l'installer...


Préparation de l'entretient hebdomadaire avec M. Ghorbel
* Est-ce qu'on part sur de l'analyse de sentiment ou on cherche d'autres méthodes ?
* Accès au cluster YARN de l'école
* Budget pour des données payantes ?
** Envoyer des offres
** Regarder Twitter
* Est-ce que les "news" sont filtrées en amont ou notre solution les prends toutes et les filtres elle-même ?
* Est-ce que les sujets doivent être mélangés pour le ML ?
** Tout ensemble

TODO
* Évaluer les solutions payantes
* Tester le cluster YARN
* Faire un draft du cahier des charges

## 20.02.2015

Réflexions
* Est-ce que les "news" sont filtrées en amont ou notre solution les prends toutes et les filtres elle-même ?

## 19.02.2015

Spark avec analyse de sentiment sur les news avec la library [textblob](http://textblob.readthedocs.org/en/dev/):
```python
# coding=utf-8
import urllib
import re
import HTMLParser
from textblob import TextBlob

exp = '<div style="width:100%;">([^/]+)</div>'
url = 'https://www.google.com/finance/company_news?%s'
h = HTMLParser.HTMLParser()

def getNQuotes(exp, url, start, num):
    params = urllib.urlencode({'q': 'SWX:SQN', 'start': start, 'num': num})
    f = urllib.urlopen(url % params)
    quotes = re.findall(exp, h.unescape(f.read().decode('utf-8')))
    if(len(quotes) < num):
        return quotes
    else:
        return quotes+getNQuotes(exp, url, start+num, num)

quotes = getNQuotes(exp, url, 0, 20)
for quote in quotes:
    print('\n' + quote + '\n')

from pyspark import SparkContext
sc = SparkContext()
dataSentencesPolarity = sc.parallelize(quotes).map(lambda x: TextBlob(re.sub('[^A-Za-z0-9 \.\']+', '',x))).map(lambda y: (str(y.upper())[:50], y.sentiment.polarity))
for k,v in sorted(dataSentencesPolarity.collect(), key=lambda x: x[1], reverse=True):
    print('KEY : %s..., \tPOLARITY : %s' % (k,v))
```
Le résultat est distribué
```
KEY : THIS WILL HELP THE EMBATTLED SNB TO PRESERVE ITS R..., 	POLARITY : 0.8
KEY : THURSDAY'S INCREDIBLE AND UNPRECEDENTED ACTION IN ..., 	POLARITY : 0.4
KEY : AN IG GROUP HOLDINGS PLC LONIGG SPOKESPERSON HAS C..., 	POLARITY : 0.4
KEY : MANY CLIENTS WERE FOLLOWING THE CONFIRMED LONGSTAN..., 	POLARITY : 0.3
KEY : FX MARKET INFRASTRUCTURE PROVIDER CLS GROUP CLS HA..., 	POLARITY : 0.3
KEY : IG GROUP HOLDINGS PLC ESTIMATED THE MARKET ROUT WO..., 	POLARITY : 0.2
KEY : THE COUNCIL IS HOLDING AN EXTRAORDINARY MEETING IN..., 	POLARITY : 0.166666666667
KEY : AS SUCH WE BELIEVE THAT THE CURRENCY WOULD NEED TO..., 	POLARITY : 0.166666666667
KEY : EARLY LAST WEEK SWISSQUOTE WHICH ACQUIRED AC MARKE..., 	POLARITY : 0.166666666667
KEY : SWISSQUOTE BANK SA AND NOMURA HOLDINGS INC. WHICH ..., 	POLARITY : 0.125
KEY : IG GROUP HOLDINGS PLC IGG ESTIMATED AN IMPACT OF A..., 	POLARITY : 0.1
KEY : WHAT'S DRIVING DOLLARYEN CONTINUALLY HIGHER IS THI..., 	POLARITY : 0.0833333333333
KEY : FOLLOWING HIGH DEMANDS FOR ITS SERVICES THE SWISSQ..., 	POLARITY : 0.08
KEY : THE CENTRAL BANK CLEARLY IS RELYING ON VERBAL INTE..., 	POLARITY : 0.0666666666667
KEY : THE SNB CAN KEEP ITS PACE OF INTERVENTIONS FOR A P..., 	POLARITY : 0.0666666666667
KEY : HEADING INTO THE RELEASE SWISSQUOTE GROUP HOLDINGS..., 	POLARITY : 0.0348148148148
KEY : JAN 16 REUTERS  SWISSQUOTE GROUP HOLDING SA   SAYS..., 	POLARITY : 0.0
KEY : GAIN CAPITAL HOLDINGS INC. ACQUIRED GLOBAL FUTURES..., 	POLARITY : 0.0
KEY : FTSE 250LISTED IG GROUP HOLDINGS PLC WHICH HAS A M..., 	POLARITY : 0.0
KEY : 10 BLOOMBERG  PAY AND BONUS LEVELS AT STATECONTROL..., 	POLARITY : 0.0
KEY : COMPAGNIE FINANCIRE TRADITION SA'S EQUITY HOLDING ..., 	POLARITY : 0.0
KEY : CURRENTLY SWISSQUOTE BANK IS CONCENTRATING ON THE ..., 	POLARITY : 0.0
KEY : GOVERNOR OF THE BOJ KURODA WILL BE HOLDING A PRESS..., 	POLARITY : 0.0
KEY : IF PASSED THE PROPOSAL WOULD REQUIRE THE CENTRAL B..., 	POLARITY : -0.05
KEY : IT'S ALL DOWN TO CENTRAL BANK CREDIBILITY AND MR. ..., 	POLARITY : -0.0777777777778
KEY : THE SNB DISCLOSED THE RESERVES TWO DAYS BEFORE IT ..., 	POLARITY : -0.0833333333333
KEY : THE ORIGINATORS ALSO EXPRESS THEIR DISAPPROVAL TO ..., 	POLARITY : -0.1125
KEY : MORGAN STANLEY CLIMBED TO THE HIGHEST SINCE 2009 A..., 	POLARITY : -0.225
```

Si on analyse la new la plus négative : Morgan Stanley climbed to the highest since 2009 and JPMorgan Chase & Co. and Goldman Sachs Group Inc. added at least 1.3 percent for the biggest gains in the Dow Jones Industrial Average.
* rien de négatif... ça dois être le mot "Average" qui pour un commentaire de film est négatif.

La new la plus positive : This will help the embattled SNB to preserve its reputation after the media outcry amid the resignation of Hildebrand, said Peter Rosenstreich, chief currency analyst at Swissquote Bank SA in Geneva. The Swiss cantons will be happy to get a share of ...
* là ok, c'est positif


Réflexions
* Est-ce que les sujets doivent être mélangés pour le ML ?
* Est-ce qu'un entrainement spécialisé par sujets peut améliorer les performances ?
* Est-ce que cela est vraiment de l'analyse de sentiments ? Pas trop de sentiments dans les messages informatifs

Réflexion sur la manière "Général" du projet

![idée général](https://github.com/wdroz/TM_2014-2015S2/blob/master/images/id%C3%A9e%20g%C3%A9n%C3%A9ral.png)


Réflexion sur la structure des données

![Structure](https://github.com/wdroz/TM_2014-2015S2/blob/master/images/data%20structure.png)

Avec cette structure, il est possible d'utiliser du machine learning plus facilement. Par exemple, savoir si cela est positif ou négatif peut aider l'analyse de sentiment.

## 18.02.2015

Vidéos sur http://spark-summit.org/2014/training
* Sujets "Spark Streaming" et "MLib"

Spark Streaming
* exemple : https://github.com/apache/spark/blob/master/examples/src/main/python/streaming/stateful_network_wordcount.py

Analyse de sentiment
* Est-ce qu'on ne risque pas d'avoir des phrases neutres en permanence ? Les messages pris sur Google finance et testé sur le site : http://text-processing.com/demo/sentiment/ donnent une polarité neutre systématiquement. 
* Il est nécessaire d'avoir un dataset spécifique au milieu de la finance et annoter {Pos, Neg, Neutre}
* Paper intéressant : http://www.lrec-conf.org/proceedings/lrec2014/pdf/1021_Paper.pdf
    * Il est possible de contacter les auteurs pour avoir un dataset annoter (297 exemples). Ce dataset est lié à la finance

Creuser "sentiwordnet"

Corpus
* Pleins de corpus intéressant ici : http://nlp.stanford.edu/links/statnlp.html mais malheureusement rien dédié à la finance.

Récupération de news sur Google finance
* Cela n'est pas difficile en python
* Création d'un petit exemple qui récupère toutes les news sur Swissquote puis qui utilise Spark pour faire un comptage des mots. Tout ça pour moins de 30 lignes de codes.
```python
# coding=utf-8
import urllib
import re

exp = '<div style="width:100%;">([^/]+)</div>'
url = 'https://www.google.com/finance/company_news?%s'

def getNQuotes(exp, url, start, num):
    params = urllib.urlencode({'q': 'SWX:SQN', 'start': start, 'num': num})
    f = urllib.urlopen(url % params)
    quotes = re.findall(exp, f.read())
    if(len(quotes) < num):
        return quotes
    else:
        return quotes+getNQuotes(exp, url, start+num, num)
    
quotes = getNQuotes(exp, url, 0, 20)
for quote in quotes:
    print('\n' + quote + '\n')
    
from pyspark import SparkContext
sc = SparkContext()
data = sc.parallelize(quotes).flatMap(lambda x: x.split(' ')).map(lambda y: (y, 1)).reduceByKey(lambda a,b: a+b)
sortedWC = sorted(data.collect(), reverse=True, key=lambda x:x[1])
for wc in sortedWC:
    print(wc)

```

## 17.02.2015

Vidéos sur http://spark-summit.org/2014/training
* Fin de la partie 1, 2, 3 et 4 de la première série de vidéos
* Pour l'autre série de vidéo, nous allons regarder uniquement les sujets "Spark Streaming" et "MLib".
    * Cela fait environ 2x25 minutes, nous allons voir ça demain.

Évaluation de solution temps-réel pour les données
* Il existe pleins de solutions et certaines sont payantes

Exemple de news par eSignal:
![news par eSignal](http://www.esignal.com/images/screenshots/livecharts_vr3-news.gif)

Pour Google finance, il y a parfois des délais : voici les délais en fonction des marchés : http://www.google.com/intl/en/googlefinance/disclaimer/?ei=mBTjVLKWHZSTwQOv-IGQAw

Pour utiliser pySpark sans utiliser le shell spécial, ces trois lignes sont nécessaires (dans ~.bashrc)
```bash
export SPARK_HOME=~/spark-1.2.1-bin-hadoop2.4
export PYTHONPATH=$SPARK_HOME/python/:$PYTHONPATH
export PYTHONPATH=$SPARK_HOME/python/build/:$PYTHONPATH
```

exemple d'une utilisation simple:
```python
from pyspark import SparkContext
from socket import gethostbyname
sc = SparkContext()
urls = ['www.developpez.com',
        'www.he-arc.ch',
        'www.hes-so.ch',
        'www.google.ch',
        'stackoverflow.com']
print(sc.parallelize(urls).map(lambda x: (x, gethostbyname(x))).collect())
```
en sortie (sans les messages d'audits)

> [('www.developpez.com', '87.98.130.52'), ('www.he-arc.ch', '157.26.64.14'), ('www.hes-so.ch', '84.16.89.24'), ('www.google.ch', '173.194.116.87'), ('stackoverflow.com', '198.252.206.140')]

Réflexion sur les données:
* Un historique permettrait de personnaliser le modèle pour chaque titre

## 16.02.2015

Réunion avec Prof. Hatem Ghorbel
* Discussion sur le début du projet
* Source de données
    * Idée : utiliser plusieurs news de sujets différents

Quels sources de données utiliser
* Sur Google finance, nous pouvons extraire des news "à la main" sans trop de difficultés.

Création d'une page : [[Format des données]]

Pour Spark - Python ou Scala ? lien intéressant : http://emptypipes.org/2015/01/17/python-vs-scala-vs-spark/
* Pour notre projet, pas de différences significatives

Installation de vmware workstation 11

Installation d'une nouvelle machine virtuelle pour utiliser Spark
* Avec Wing Ide 5

Début de suivi du tutoriel vidéo : http://spark-summit.org/2014/training
* Nous en sommes à 2h05
* Nous pouvons créer et exécuter des tâches en local.