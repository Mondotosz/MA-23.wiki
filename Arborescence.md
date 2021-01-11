<!-- Uncomment the following line if you don't use github flavored markdown -->
<!-- <link rel ="stylesheet" type="text/css" href="style/style.css"> -->

# Arborescence d'organisation et fichiers
## Arborescence de l'annuaire AD
* Sys03.local
    * <img src="assets/folder.svg" height="16"> Approvisionnement
        * <img src="assets/groups.svg" height="16"> dl_Approvisionnement
        * <img src="assets/user.svg" height="16"> Jose Dorthe
    * <img src="assets/folder.svg" height="16"> Direction Generale
        * <img src="assets/groups.svg" height="16"> dl_DirectionGenerale
        * <img src="assets/user.svg" height="16"> Marc Muller
    * <img src="assets/folder.svg" height="16"> Developpement
        * <img src="assets/groups.svg" height="16"> dl_Developpement
        * <img src="assets/user.svg" height="16"> Valerie Vincent
    * <img src="assets/folder.svg" height="16"> Finance
        * <img src="assets/groups.svg" height="16"> dl_Finance
        * <img src="assets/user.svg" height="16"> Blaise Simon
        * <img src="assets/folder.svg" height="16"> Back-Office
            * <img src="assets/groups.svg" height="16"> dl_BackOffice
            * <img src="assets/user.svg" height="16"> Anne Blaser
        * <img src="assets/folder.svg" height="16"> Compatibilite
            * <img src="assets/groups.svg" height="16"> dl_Compatibilite
            * <img src="assets/user.svg" height="16"> Isabelle Crausaz
        * <img src="assets/folder.svg" height="16"> Informatique
            * <img src="assets/groups.svg" height="16"> dl_Informatique
            * <img src="assets/user.svg" height="16"> AdminIT03
    * <img src="assets/folder.svg" height="16"> Logistique
        * <img src="assets/groups.svg" height="16"> dl_Logistique
        * <img src="assets/user.svg" height="16"> Jean-Michel Blaser
    * <img src="assets/folder.svg" height="16"> Production
        * <img src="assets/groups.svg" height="16"> dl_Production
        * <img src="assets/user.svg" height="16"> Jurg Hafeli
    * <img src="assets/folder.svg" height="16"> Ressources Humaines
        * <img src="assets/groups.svg" height="16"> dl_RessourcesHumaines
        * <img src="assets/user.svg" height="16"> Marianne Hasler
        * <img src="assets/user.svg" height="16"> Murielle Jaton
    * <img src="assets/folder.svg" height="16"> Vente
        * <img src="assets/groups.svg" height="16"> dl_Vente
        * <img src="assets/folder.svg" height="16"> Industrie
            * <img src="assets/groups.svg" height="16"> dl_Industrie
            * <img src="assets/user.svg" height="16"> Roland Durring
        * <img src="assets/folder.svg" height="16"> Suisse Allemanique
            * <img src="assets/groups.svg" height="16"> dl_SuisseAllemanique
            * <img src="assets/user.svg" height="16"> Marcel Wachter
        * <img src="assets/folder.svg" height="16"> Suisse Latine
            * <img src="assets/groups.svg" height="16"> dl_SuisseLatine
            * <img src="assets/user.svg" height="16"> Jacques Yerly            

## Tableau des groupes
<table>
    <thead>
        <tr>
            <th><img src="assets/groups.svg" height="16"> Groupes</th>
            <th><img src="assets/user.svg" height="16"> Utilisateurs</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>dl_Approvisionnement</td>
            <td>Jose Dorthe</td>
        </tr>
        <tr>
            <td>dl_DirectionGenerale</td>
            <td>Marc Muller</td>
        </tr>
        <tr>
            <td>dl_Developpement</td>
            <td>Valerie Vincent</td>
        </tr>
        <tr>
            <td>dl_Finance</td>
            <td>Blaise Simon</td>
        </tr>
        <tr>
            <td>dl_BackOffice</td>
            <td>Anne Blaser</td>
        </tr>
        <tr>
            <td>dl_Comptabilite</td>
            <td>Isabelle Crausaz</td>
        </tr>
        <tr>
            <td>dl_Informatique</td>
            <td>AdminIT03</td>
        </tr>
        <tr>
            <td>dl_Logistique</td>
            <td>Jean-Michel Blaser</td>
        </tr>
        <tr>
            <td>dl_Production</td>
            <td>Jurg Hafeli</td>
        </tr>
        <tr>
            <td rowspan="2">dl_RessourcesHumaines</td>
            <td>Marianne Hasler</td>
        </tr>
        <tr>
            <td>Murielle Jaton</td>
        </tr>
        <tr>
            <td rowspan="3">dl_Vente</td>
            <td>dl_Industrie</td>
        </tr>
        <tr>
            <td>dl_SuisseAllemanique</td>
        </tr>
        <tr>
            <td>dl_SuisseLatine</td>
        </tr>
        <tr>
            <td>dl_Industrie</td>
            <td>Roland Durring</td>
        </tr>
        <tr>
            <td>dl_SuisseAllemanique</td>
            <td>Marcel Wachter</td>
        </tr>
        <tr>
            <td>dl_SuisseLatine</td>
            <td>Jacques Yerly</td>
        </tr>
    </tbody>
</table>

## Structure de dossiers de partages
* SRV031
    * D:\ (DATA)
        * Profils
        * Services
            * Approvisionnement
            * Back-Office
            * Compatibilite
            * Developpement
            * DirectionGenerale
            * Finances
            * Informatique
            * Logistique
            * Production
            * RessourcesHumaines
            * Vente
                * Industrie
                * SuisseAllemanique
                * SuisseLatine
        * Utilisateurs
* SRV032
    * D:\ (DIST)
        * Public
        * Logiciels

## Permissions NTFS
<table>
    <thead>
        <tr>
            <th></th>
            <th>System</th>
            <th>Createur Proprietaire</th>
            <th>Admins du domaine</th>
            <th>Utilisateurs du domaine</th>
            <th>dl_Approvisionnement</th>
            <th>dl_BackOffice</th>
            <th>dl_Comptabilite</th>
            <th>dl_Developpement</th>
            <th>dl_DirectionGenerale</th>
            <th>dl_Finance</th>
            <th>dl_Informatique</th>
            <th>dl_Logistique</th>
            <th>dl_Production</th>
            <th>dl_RessourcesHumaines</th>
            <th>dl_Vente</th>
            <th>dl_Industrie</th>
            <th>dl_SuisseAllemanique</th>
            <th>dl_SuisseLatine</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>D:\</th>
            <td></td>
            <td></td>
            <td>CT</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th>D:\Profils</th>
            <td>CT</td>
            <td>M (subfolders and files only)</td>
            <td>CT</td>
            <td>List folder, Create folders (this folder only)</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th>D:\Services</th>
            <td></td>
            <td></td>
            <td>CT</td>
            <td>List folder (this folder only)</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th>D:\Services\Approvisionnement</th>
            <td></td>
            <td></td>
            <td>CT</td>
            <td></td>
            <td>M</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th>D:\Services\Back-Office</th>
            <td></td>
            <td></td>
            <td>CT</td>
            <td></td>
            <td></td>
            <td>M</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th>D:\Services\Comptabilite</th>
            <td></td>
            <td></td>
            <td>CT</td>
            <td></td>
            <td></td>
            <td></td>
            <td>M</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th>D:\Services\Developpement</th>
            <td></td>
            <td></td>
            <td>CT</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td>M</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th>D:\Services\DirectionGenerale</th>
            <td></td>
            <td></td>
            <td>CT</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td>M</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th>D:\Services\Finances</th>
            <td></td>
            <td></td>
            <td>CT</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td>M</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th>D:\Services\Informatique</th>
            <td></td>
            <td></td>
            <td>CT</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td>M</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th>D:\Services\Logistique</th>
            <td></td>
            <td></td>
            <td>CT</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td>M</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th>D:\Services\Production</th>
            <td></td>
            <td></td>
            <td>CT</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td>M</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th>D:\Services\RessourcesHumaines</th>
            <td></td>
            <td></td>
            <td>CT</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td>M</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th>D:\Services\Vente</th>
            <td></td>
            <td></td>
            <td>CT</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td>M</td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th>D:\Services\Vente\Industrie</th>
            <td></td>
            <td></td>
            <td>CT</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td>M</td>
            <td>M</td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th>D:\Services\Vente\SuisseAllemanique</th>
            <td></td>
            <td></td>
            <td>CT</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td>M</td>
            <td></td>
            <td>M</td>
            <td></td>
        </tr>
        <tr>
            <th>D:\Services\Vente\SuisseLatine</th>
            <td></td>
            <td></td>
            <td>CT</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td>M</td>
            <td></td>
            <td></td>
            <td>M</td>
        </tr>
        <tr>
            <th>D:\Utilisateurs</th>
            <td></td>
            <td></td>
            <td>CT</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th>D:\Logiciels</th>
            <td></td>
            <td></td>
            <td>CT</td>
            <td>LX</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th>D:\Public</th>
            <td></td>
            <td></td>
            <td>CT</td>
            <td>M</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
    </tbody>
</table>

## Permissions de partage
<table>
    <thead>
        <tr>
            <th><img src="assets/share.svg" height="16"> Partages</th>
            <th><img src="assets/groups.svg" height="16"> Admins du domaine</th>
            <th><img src="assets/groups.svg" height="16"> Utilisateurs du domaine</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>\\SRV031\Profils$</td>
            <td>CT</td>
            <td>M</td>
        </tr>
        <tr>
            <td>\\SRV031\Services</td>
            <td>CT</td>
            <td>M</td>
        </tr>
        <tr>
            <td>\\SRV031\Utilisateurs$</td>
            <td>CT</td>
            <td>M</td>
        </tr>
        <tr>
            <td>\\SRV032\Public</td>
            <td>CT</td>
            <td>M</td>
        </tr>
        <tr>
            <td>\\SRV032\Logiciels</td>
            <td>CT</td>
            <td>M</td>
        </tr>
    </tbody>
</table>