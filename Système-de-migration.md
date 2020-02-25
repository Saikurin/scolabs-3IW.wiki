

# Système de migration Scolabs

Afin d'avoir un historique des migrations sur la base de données, une table _migration_ a été créée.

### Structure de la table

| Champ         | Type                          |Options                      			| Exemple |
|----------------|------------------------------|---------------------------------------|-----------------|
|id_migration    | INT(11)        				|Not Null / Auto Increment / Primary Key | 1 |
|version         | CHAR(21)          			|Not Null / Unique            			| Version20200224124809 |

Si toutes fois cette table venait à être supprimé ou à ne pas être créée, lors du script d'exécution des migrations, la table serait automatiquement créée.

### Scripts

Deux scripts ont été crées pour gérer les migrations.
- generateMigration.php
	> Le script permet de générer une migration dans le dossier ___migrations___ à la racine du projet.
	Le nom du fichier est comme suit : **Version{ANNEE}{MOIS}{JOUR}{HEURES}{MINUTES}{SECONDES}.php**
	
	>Deux fonctions sont présentes dans la classe générée : up() et down()
	>- La fonction _up()_ permet de mettre à jour la base de données.
	>- La fonction _down()_ de rétrograder sur la version précédente.
- migrations.php
	> Ce script accepte deux paramètres facultatifs.
	>- La version a exécuté avec l'option --version
	>- La direction à prendre pour la migration avec l'option --to.
	
	>Si la direction n'est pas précisé la direction _up_ sera exécutée par défaut
	**ATTENTION : L'option to ne fonctionne pas sans l'option version**
	
	>Si la migration est exécutée avec succès, le numéro de la version est insérée en base de données
	Si aucun paramètre n'est envoyé au script, toutes les migrations non présente en base de données seront exécutées et leur version seront également insérée dans la base de données.
	>* `php script/migrations.php --version=20200225102030 --to=up`
	>* `php script/migrations.php --version=20200225102030`
	>* `php script/migrations.php`

## Exemple de code de migration

```PHP
<?php   
class Version20200224124809 extends Migrations {  
	  public function up()  
	 {
	   $this->executeSQL("SELECT 1 + 1");  
	 }  
	  public function down()  
	 {
	   $this->executeSQL("SELECT 1 - 1");  
	 }
 }
```