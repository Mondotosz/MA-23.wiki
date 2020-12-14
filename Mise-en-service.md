# Documentation de mise en service pour MA-23
## Labelisation des disques
<table>
    <thead>
        <tr>
            <th>Disque</th>
            <th>Nom</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1</td>
            <td>A03G-1</td>
        </tr>
        <tr>
            <td>2</td>
            <td>A03G-2</td>
        </tr>
        <tr>
            <td>3</td>
            <td>A03D-1</td>
        </tr>
        <tr>
            <td>4</td>
            <td>A03D-2</td>
        </tr>
    </tbody>
</table>

## Configuration RAID Hardware
* Effacement des anciens RAID
* Creation des nouveaux RAID en RAID 1
<table>
    <thead>
        <tr>
            <th>RAID</th>
            <th>Disque 1</th>
            <th>Disque 2</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>A03G</td>
            <td>A03G-1</td>
            <td>A03G-2</td>
        </tr>
        <tr>
            <td>A03D</td>
            <td>A03D-1</td>
            <td>A03D-2</td>
        </tr>
    </tbody>
</table>

## Installation des servers sous windows server 2016
<table>
    <thead>
        <tr>
            <th></th>
            <th>SRV031</th>
            <th>SRV032</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Langue</td>
            <td colspan="2">Francais</td>
        </tr>
        <tr>
            <td>Clavier</td>
            <td colspan="2">FR Suisse</td>
        </tr>
        <tr>
            <td>Utilisateur</td>
            <td colspan="2">Administrateur</td>
        </tr>
        <tr>
            <td>Mot de passe</td>
            <td colspan="2">Pa$$w0rd</td>
        </tr>
    </tbody>
</table>

## Configuration des serveurs
<table>
    <thead>
        <tr>
            <th>Serveur</th>
            <th>SRV031</th>
            <th>SRV032</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>IP</th>
            <td>192.168.3.21</td>
            <td>192.168.3.22</td>
        </tr>
        <tr>
            <th>Mask de réseau</th>
            <td colspan="2">255.255.255.0</td>
        </tr>
        <tr>
            <th>Passerelle par défaut</th>
            <td colspan="2">192.168.3.1</td>
        </tr>
        <tr>
            <th>DNS1</th>
            <td colspan="2">192.168.3.21</td>
        </tr>
        <tr>
            <th>DNS2</th>
            <td colspan="2">192.168.3.22</td>
        </tr>
        <tr>
            <th>Suffixe DNS</th>
            <td colspan="2">Sys03.local</td>
        </tr>
    </tbody>
</table>

Désactivation des intérfaces ethernet secondaires
## Installation des drivers manquants
[Support Hewlett Packard Enterprise ProLiant MicroServer Gen10](https://support.hpe.com/hpesc/public/km/product/1009955119/hpe-proliant-microserver-gen10-models?ismnp=0&l5oid=1009955118#t=DriversandSoftware&sort=relevancy&layout=table&numberOfResults=25&f:@kmswsoftwaretypekey=[swt8000093,swt8000113]&f:@contenttype=[Software]&f:@kmswtargetproductbaseenvironmentlatest=[1009955119_Microsoft]&f:@kmswtargetproductenvironmentlatest=[1009955119_Microsoft%20Windows%20Server%202016])
* [cp031155.exe : HPE Broadcom NX 1GB driver](https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_c57fce6a475a40f78bcf6d9851&swEnvOid=4231)
* [MSUSetup_v4.1.0.2031 : Marvell driver](https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_32cf817ed73a450a998a6ffb0b&swEnvOid=4231)
* [AMD_chipset_driver_WS2016_W10 : AMD drivers](https://support.hpe.com/hpsc/swd/public/detail?swItemId=MTX_2e6274e362eb4e3991bf592759&swEnvOid=4231)

Reduction de la partition C: à 100GB
## Installation des DHCP
<table>
    <thead>
        <tr>
            <th></th>
            <th>SRV031</th>
            <th>SRV032</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td></td>
            <td colspan="2">Ajout du role DHCP</td>
        </tr>
        <tr>
            <td></td>
            <td colspan="2">Création du groupe et utilisateur "admin DHCP"</td>
        </tr>
        <tr>
            <td></td>
            <td colspan="2">Création des étendues</td>
        </tr>
        <tr>
            <td>Début</td>
            <td>192.168.3.40</td>
            <td>192.168.3.100</td>
        </tr>
        <tr>
            <td>Fin</td>
            <td>192.168.3.99</td>
            <td>192.168.3.159</td>
        </tr>
        <tr>
            <td>Routeur</td>
            <td colspan="2">192.168.3.1</td>
        </tr>
        <tr>
            <td>Suffixe DNS</td>
            <td colspan="2">Sys03.local</td>
        </tr>
    <tbody>
</table>

## Installation de l'AD DS
1. SRV031
    * Nouvelle forêt : Sys03.local
    * Mot de passe de restoration : Pa$$w0rd
    * NetBIOS : SYS03
2. SRV032
    * Domaine existant : Sys03.local
    * mot de passe de restoration : Pa$$w0rd
3. Autorisation des DHCP dans l'AD
4. Création des Unités d'Organisation selon l'arborescence
5. Création des groupes dans les bon UO
6. Création des utilisateurs dans les bons UO
    * Nomenclature = prenom.nom@sys03.local
    * Mots de passes = Pa$$w0rd
    * Pas d'expiration
    * Ajout des utilisateurs dans les groupes appropriés
    
## Configuration des partages de fichiers
1. SRV031
    * Création d'une partition D: (DATA) sur l'espace restant du disque
    * Création des dossiers selon organigramme
    * Gestion des permissions NTFS en partant de la racine
    * Ouverture des partages
2. SRV032
    * Création d'une partition D: (DIST) de 100GB
    * Création des dossiers
    * Gestion des permissions NTFS en partant de la racine
    * Overture des partages
3. Mappage des partages
    * Profils et lecteur personnel via l'annuaire sous l'onglet profil
    * Partages de services et partages public via GPO

## Installation d'un client
1. Installation
   * langue : Francais
   * Clavier : Francais (Suisse)
   * Region : Francais (Suisse)
   * Version : Windows 10 Enterprise
   * Partitions : Par défaut
     * System : 549 MB
     * C:\ : 111.3 GB
2. Configuration
   * Utilisateur : Admin
   * Mot de passe : Pa$$w0rd
   * Nom d'hote : CLI031
   * Verification de la configuration automatique IP
3. Ajout au domaine
   * Domaine : Sys03.local
   * Tester le bon fonctionnement des utilisateurs