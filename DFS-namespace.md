# Documentation DFS
## Introduction
Une zone de nom dns est un partage distribué par plusieurs machines
Un groupe de replication
## Mise en place d'une zone DFS
* Nouvel espace de nom
  * Serveur : SRV031
  * Nom de partage
  * Creation/Selection du dossier à partager
  * Modifier les permissions de partage
    * Admins du domaine : CT
    * Utilisateurs du domaine : M
  * Choix du type d'espace
    * Sys03.local\\{nom de partage}
## Mise en place d'un groupe de replication
* Nouveau groupe de replication
  * Type : Multi-usage 
  * Nom : SYS03
  * Domaine : Sys03.local
  * Membres
    * SRV031
    * SRV032
  * Topologie : Maille
  * Replication : continue
  * Serveur primaire : SRV031
  * Dossier(s) à répliquer : path(s)
  * Chemin local sur les autres membres : path