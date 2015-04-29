# Environnements

## Hébergement
Le site sera hébergé par OVH.  
Le site v1 est sur http://www.bbbl.fr et sera maintenu tant qu'il y aura des compétitions sur BBV1.  
Le site v2 possèdera soit une autre url, soit un sous domaine, soit sera un sous répertoire du site V1.  
Une fois l'ensemble des compétitions passées sur BBV2, le site V1 pourra être supprimé ou archivé.  

## PHP
OVH ne maintient plus les versions de php inférieures à 5.3 et symfony requierant au moins du 5.3.3, on prendre une version de php >= 5.3.3

## Symfony
Le site sera développé avec le framework [symfony](http://symfony.com/download) et suivra les upgrades stables ainsi que celles nécessaires aux besoins techniques de certains développements. La version minimum de php nécessaire est à priori la 5.3.3.
### Liens
[Tutoriel Symfony](http://openclassrooms.com/courses/developpez-votre-site-web-avec-le-framework-symfony2)  
[Bundles Symfony 2](http://knpbundles.com/) ; les bundles sont des modules qui permettent de s'éviter un tas de développements.

## Versionning
Le versionning du code du site sera fait avec git sur github. Le compte partagé pour le projet est [BloodBowlBastonLeague](https://github.com/BloodBowlBastonLeague) et le projet est [LeagueManager](https://github.com/BloodBowlBastonLeague/LeagueManager). Les contributeurs le feront avec leur propre compte github.

## Développement
Les développements seront fait en local en installant le site. (si possible)


Pour lancer le serveur en local
`php app/console server:run`

## Forum
La nouvelle version du forum sera du phpBB avec sessions utilisateurs partagées entre le site et le forum.
phpBB 3.1 requiert la version PHP 5.3.3 ainsi que mySQL 3.23.
phpBB 3.1 propose une intégration avec Symfony -> Point à étudier

