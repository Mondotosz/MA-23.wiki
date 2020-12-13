# Arborescence d'organisation et fichiers
## Arborescence de l'annuaire AD
* Sys03.local
    * <img src="assets/folder.svg" style="height:1em"> Approvisionnement
        * <img src="assets/groups.svg" style="height:1em"> dl_Approvisionnement
        * <img src="assets/user.svg" style="height:1em"> Jose Dorthe
    * <img src="assets/folder.svg" style="height:1em"> Direction Generale
        * <img src="assets/groups.svg" style="height:1em"> dl_DirectionGenerale
        * <img src="assets/user.svg" style="height:1em"> Marc Muller
    * <img src="assets/folder.svg" style="height:1em"> Developpement
        * <img src="assets/groups.svg" style="height:1em"> dl_Developpement
        * <img src="assets/user.svg" style="height:1em"> Valerie Vincent
    * <img src="assets/folder.svg" style="height:1em"> Finance
        * <img src="assets/groups.svg" style="height:1em"> dl_Finance
        * <img src="assets/user.svg" style="height:1em"> Blaise Simon
        * <img src="assets/folder.svg" style="height:1em"> Back-Office
            * <img src="assets/groups.svg" style="height:1em"> dl_BackOffice
            * <img src="assets/user.svg" style="height:1em"> Anne Blaser
        * <img src="assets/folder.svg" style="height:1em"> Compatibilite
            * <img src="assets/groups.svg" style="height:1em"> dl_Compatibilite
            * <img src="assets/user.svg" style="height:1em"> Isabelle Crausaz
        * <img src="assets/folder.svg" style="height:1em"> Informatique
            * <img src="assets/groups.svg" style="height:1em"> dl_Informatique
            * <img src="assets/user.svg" style="height:1em"> AdminIT03
    * <img src="assets/folder.svg" style="height:1em"> Logistique
        * <img src="assets/groups.svg" style="height:1em"> dl_Logistique
        * <img src="assets/user.svg" style="height:1em"> Jean-Michel Blaser
    * <img src="assets/folder.svg" style="height:1em"> Production
        * <img src="assets/groups.svg" style="height:1em"> dl_Production
        * <img src="assets/user.svg" style="height:1em"> Jurg Hafeli
    * <img src="assets/folder.svg" style="height:1em"> Vente
        * <img src="assets/groups.svg" style="height:1em"> dl_Vente
        * <img src="assets/folder.svg" style="height:1em"> Industrie
            * <img src="assets/groups.svg" style="height:1em"> dl_Industrie
            * <img src="assets/user.svg" style="height:1em"> Roland Durring
        * <img src="assets/folder.svg" style="height:1em"> Suisse Allemanique
            * <img src="assets/groups.svg" style="height:1em"> dl_SuisseAllemanique
            * <img src="assets/user.svg" style="height:1em"> Marcel Wachter
        * <img src="assets/folder.svg" style="height:1em"> Suisse Latine
            * <img src="assets/groups.svg" style="height:1em"> dl_SuisseLatine
            * <img src="assets/user.svg" style="height:1em"> Jacques Yerly            

## Tableau des groupes
<table>
    <thead>
        <tr>
            <th><img src="assets/groups.svg" style="height:1em"> Groupes</th>
            <th><img src="assets/user.svg" style="height:1em"> Utilisateurs</th>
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