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
* cp031155.exe : HPE Broadcom NX 1GB driver
* MSUSetup_v4.1.0.2031 : Marvell driver
* AMD_chipset_driver_WS2016_W10 : AMD drivers

Reduction de la partition C: à 100GB
## Installation des DHCP

## Installation de l'AD DS