
<link rel ="stylesheet" type="text/css" href="style/style.css">

# Arborescence d'organisation et fichiers
## Arborescence de l'annuaire AD
* Sys03.local
    * <img src="assets/folder.svg"> Approvisionnement
        * <img src="assets/groups.svg"> dl_Approvisionnement
        * <img src="assets/user.svg"> Jose Dorthe
    * <img src="assets/folder.svg"> Direction Generale
        * <img src="assets/groups.svg"> dl_DirectionGenerale
        * <img src="assets/user.svg"> Marc Muller
    * <img src="assets/folder.svg"> Developpement
        * <img src="assets/groups.svg"> dl_Developpement
        * <img src="assets/user.svg"> Valerie Vincent
    * <img src="assets/folder.svg"> Finance
        * <img src="assets/groups.svg"> dl_Finance
        * <img src="assets/user.svg"> Blaise Simon
        * <img src="assets/folder.svg"> Back-Office
            * <img src="assets/groups.svg"> dl_BackOffice
            * <img src="assets/user.svg"> Anne Blaser
        * <img src="assets/folder.svg"> Compatibilite
            * <img src="assets/groups.svg"> dl_Compatibilite
            * <img src="assets/user.svg"> Isabelle Crausaz
        * <img src="assets/folder.svg"> Informatique
            * <img src="assets/groups.svg"> dl_Informatique
            * <img src="assets/user.svg"> AdminIT03
    * <img src="assets/folder.svg"> Logistique
        * <img src="assets/groups.svg"> dl_Logistique
        * <img src="assets/user.svg"> Jean-Michel Blaser
    * <img src="assets/folder.svg"> Production
        * <img src="assets/groups.svg"> dl_Production
        * <img src="assets/user.svg"> Jurg Hafeli
    * <img src="assets/folder.svg"> Vente
        * <img src="assets/groups.svg"> dl_Vente
        * <img src="assets/folder.svg"> Industrie
            * <img src="assets/groups.svg"> dl_Industrie
            * <img src="assets/user.svg"> Roland Durring
        * <img src="assets/folder.svg"> Suisse Allemanique
            * <img src="assets/groups.svg"> dl_SuisseAllemanique
            * <img src="assets/user.svg"> Marcel Wachter
        * <img src="assets/folder.svg"> Suisse Latine
            * <img src="assets/groups.svg"> dl_SuisseLatine
            * <img src="assets/user.svg"> Jacques Yerly            

## Tableau des groupes
<table>
    <thead>
        <tr>
            <th><img src="assets/groups.svg"> Groupes</th>
            <th><img src="assets/user.svg"> Utilisateurs</th>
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
            <th>dl_DirectionGenerale</th>
            <th>dl_Developpement</th>
            <th>dl_Finance</th>
            <th>dl_BackOffice</th>
            <th>dl_Comptabilite</th>
            <th>dl_Informatique</th>
            <th>dl_Logistique</th>
            <th>dl_Production</th>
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
        </tr>
        <tr>
            <th>D:\Profils</th>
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
        </tr>
        <tr>
            <th>D:\Services</th>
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
        </tr>
        <tr>
            <th>D:\Services\Approvisionnement</th>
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
        </tr>
        <tr>
            <th>D:\Services\Back-Office</th>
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
        </tr>
        <tr>
            <th>D:\Services\Comptabilite</th>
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
            <td></td>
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
            <td></td>
            <td></td>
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
            <td></td>
            <td></td>
            <td></td>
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
        </tr>
    </tbody>
</table>