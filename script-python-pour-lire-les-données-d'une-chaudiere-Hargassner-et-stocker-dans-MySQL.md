Le matériel nécessaire :

    1 raspberry pi fonctionnel avec Raspbian installé (ou autre serveur linux)
    1 base de données MySQL ou MariaDB en local ou sur un autre serveur , NAS...


pré-requis :   
mettez a jour vos package pour obtenir la derniere version des librairies :  
`sudo apt-get update`

- installer la librairie python-mysqldb (permet à python de dialoguer avec une base MySQL,MariaDB,SQLite)  

`sudo apt-get install python-mysqldb`

en option : 
- installer SQlite3 pour utiliser l'option backup.  

`sudo apt-get install sqlite3`

Puis déposez le script dans un répertoire , modifiez les paramètres à l'intérieur , pensez a mettre le paramètre MODEBACKUP à FALSE si vous n'utilisez pas SQlite et c'est tout.  
l'option backup permet de stocker les données dans une base SQlite en local en cas d’indisponibilité de la base MySQL
 puis restore les mesures depuis SQlite vers MySQL dés que celle ci est de nouveau dispo.  

le script tourne en permanence et alimente la base de données.
l'ideal est de le faire démarrer au boot