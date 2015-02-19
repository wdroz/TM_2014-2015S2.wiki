# Journal de travail

## 19.02.2015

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