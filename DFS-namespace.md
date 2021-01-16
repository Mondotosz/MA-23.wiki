# Documentation DFS

## Introduction

Une zone de nom DFS est un partage distribué par plusieurs machines accessible sous un nom. Par exemple : "\\\\Sys03.local\\public".
L'avantage d'une zone de nom DFS est que le partage est fourni par le premier serveur qui répond. C'est à dire, le plus proche ou le moins surchargé. Cela permet de reduire la latence et à améliorer l'experience de l'utilisateur.

Un groupe de replication contient plusieurs servers et permet de synchroniser des dossiers entre eux.

Il est important dans notre cas de mettre en place les deux car l'utilisateur veux les mêmes fichiers peu importe leur provenance.

## Mise en place d'une zone DFS

- Nouvel espace de nom
  - <table>
      <thead>
        <tr>
          <th>Espace de nom</th>
          <th>Serveur</th>
          <th>Dossier</th>
          <th>Type</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Logiciels</td>
          <td>SRV032</td>
          <td>D:\Logiciels</td>
          <td rowspan="5">Domaine</td>
        </tr>
        <tr>
          <td>Profiles$</td>
          <td>SRV031</td>
          <td>D:\Profiles</td>
        </tr>
        <tr>
          <td>Public</td>
          <td>SRV032</td>
          <td>D:\Public</td>
        </tr>
        <tr>
          <td>Services</td>
          <td>SRV031</td>
          <td>D:\Services</td>
        </tr>
        <tr>
          <td>Utilisateurs$</td>
          <td>SRV031</td>
          <td>D:\Utilisateurs</td>
        </tr>
      </tbody>
    </table>
  - Permissions de partage et NTFS identiques au partage standard.
    - Admins du domaine : CT
    - Utilisateurs du domaine : M

## Mise en place d'un groupe de replication

- Nouveau groupe de replication

  - <table>
      <thead>
        <tr>
          <th>Type</th>
          <th>Nom</th>
          <th>Domaine</th>
          <th>Membres</th>
          <th>Topologie</th>
          <th>Replication</th>
          <th>Membre primaire</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td rowspan="2">Multi-usage</td>
          <td rowspan="2">SYS03</td>
          <td rowspan="2">Sys03.local</td>
          <td>SRV031</td>
          <td rowspan="2">Maille</td>
          <td rowspan="2">Continue</td>
          <td rowspan="2">SRV031</td>
        </tr>
        <tr>
          <td>SRV032</td>
        </tr>
      </tbody>
    </table>

  - <table>
      <thead>
        <tr>
          <th>Chemin pour SRV031</th>
          <th>Chemin pour SRV032</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>D:\Logiciels</td>
          <td>D:\Logiciels</td>
        </tr>
        <tr>
          <td>D:\Profiles</td>
          <td>D:\Profiles</td>
        </tr>
        <tr>
          <td>D:\Public</td>
          <td>D:\Public</td>
        </tr>
        <tr>
          <td>D:\Services</td>
          <td>D:\Services</td>
        </tr>
        <tr>
          <td>D:\Utilisateurs</td>
          <td>D:\Utilisateurs</td>
        </tr>
      </tbody>
    </table>
