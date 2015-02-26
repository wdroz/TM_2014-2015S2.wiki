# Journal de travail

## 26.02.2015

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