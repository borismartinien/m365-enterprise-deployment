# Phase 08 - Hybrid Identity
### Objectif
Implémenter un environnement hybride avec Active Directory et Microsoft Entra ID afin que les identités crée a partir de l environnement local se synchronise automatiquement dans entra. 

### Technologies
  ##### -Active Directory Domain Services
nous avons installer et configurer le service Active directory sur un serveur local (VM Windows server 2022) nous avons également configurer le services Dns pour le nom de domaine local. chaque compte utilisateur possède désormais un nom de domaine local et un nom de domaine cloud

  ##### -Microsoft Entra Connect
nous l avons installer et configurer sur le serveur AD local afin de permettre la synchronisation des identités locale vers le cloud

  ##### -Microsoft Entra ID
Dans la console nous pouvons voir que toutes les identités locales  ( pc, compte utilisateur , mot de passe , groupes ...etc ) sont désormais répliqués dans le cloud   

### Scénario
Synchronisation des identités entre l'environnement local et Microsoft 365.
