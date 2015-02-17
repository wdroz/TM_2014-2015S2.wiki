# Journal de travail

## 17.02.2015

Vidéos sur http://spark-summit.org/2014/training
* Fin de la partie 1, 2, 3 et 4 de la première série de vidéos
* Pour l'autre série de vidéo, nous allons regarder uniquement les sujets "Spark Streaming" et "MLib".
    * Cela fait environ 2x25 minutes, nous allons voir ça demain.

Evaluation de solution temps-réel pour les données
* Il existe pleins de solutions et certaines sont payantes

Exemple de new par esignal:
![news par eSignal](http://www.esignal.com/images/screenshots/livecharts_vr3-news.gif)

Pour Google finance, il y a parfois des délais : voici les délais en fonction des marchés : http://www.google.com/intl/en/googlefinance/disclaimer/?ei=mBTjVLKWHZSTwQOv-IGQAw

Pour utiliser pySpark sans utiliser le shell special, ces trois lignes sont necessaire (dans ~.bashrc)
```bash
export SPARK_HOME=/home/droz/spark-1.2.1-bin-hadoop2.4
export PYTHONPATH=$SPARK_HOME/python/:$PYTHONPATH
export PYTHONPATH=$SPARK_HOME/python/build/:$PYTHONPATH
```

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
** Nous en sommes à 2h05
** Nous pouvons créer et exécuter des tâches en local.