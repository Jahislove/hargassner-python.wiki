Le matériel nécessaire :

    1 raspberry pi fonctionnel avec Raspbian installé (ou autre serveur linux)
    1 base de données MySQL ou MariaDB en local ou sur un autre serveur , NAS...


pré-requis :   
il faut créer une base avant de commencer. ceci se fait en exécutant les 2 requetes fournies:  
`create_table_consommation.sql  `  
`create_table_data.sql  `  
pour executer  ces requete, le plus facile est de passer par PhpMyadmin ou sinon en ligne de commande sur la machine qui héberge MySQL (google est votre ami)
ces 2 requetes vont créer 2 tables qui pourront etre rempli par le script.

il faut aussi faire ceci : 
mettez a jour vos package pour obtenir la derniere version des librairies :  
`sudo apt-get update`

- installer la librairie python-mysqldb (permet à python de dialoguer avec une base MySQL,MariaDB,SQLite)  

`sudo apt-get install python-mysqldb`

en option : 
- installer SQlite3 pour utiliser l'option backup.  

`sudo apt-get install sqlite3`

Puis déposez le script dans un répertoire de votre choix , par exemple /home/pi/hargassner
modifiez les paramètres à l'intérieur du script ( IP, password, PATH vers ce script...), pensez a mettre le paramètre MODEBACKUP à FALSE si vous n'utilisez pas SQlite et c'est tout.  
l'option backup permet de stocker les données dans une base SQlite en local en cas d’indisponibilité de la base MySQL
 puis restore les mesures depuis SQlite vers MySQL dés que celle ci est de nouveau dispo.  

le script tourne en permanence et alimente la base de données.

pour qu'il continue a tourner meme une fois la connexion fermée , il faut utiliser la commande nohup:
`nohup sudo python harg.py &`

mais meme cela n'est pas l'ideal . le mieux est de le faire démarrer au boot en tant que service.
mais pour ca il faut chercher sur google , ca change beaucoup d'un linux a l'autre