# Analyse et réflexion sur la sécurité

## 1. Analyse de l'infrastructure initiale

### Points faibles
1. **Absence de segmentation** : tous les postes d'un même switch partagent le même domaine de diffusion; un poste compromis peut atteindre les autres, et le trafic entre les deux réseaux est entièrement permis.
2. **Aucun filtrage du trafic** : sans ACL ni pare-feu, le routeur transmet tout.
3. **Accès non protégé aux équipements** : sans mots de passe sur le mode privilégié, la console et les lignes VTY, la configuration peut être lue et modifiée par n'importe qui y accédant.
4. **Ports des switches ouverts** : les ports inutilisés sont actifs et n'importe quel appareil branché obtient l'accès.
5. **Aucune journalisation ni surveillance** : une intrusion passerait inaperçue.

### Améliorations
1. Segmenter avec des VLANs (VLAN 10 Administration, VLAN 20 Finance) et filtrer le trafic entre eux avec des ACL.
2. Sécuriser l'accès au routeur : mots de passe complexes de 12 caractères minimum, chiffrés, et compte administrateur dédié (privilège 15).
3. Désactiver les ports inutilisés et activer la sécurité de port (*port security*).
4. Mettre à jour régulièrement l'IOS et sauvegarder les configurations.

### Protocoles et outils de sécurité
1. **SSH** à la place de Telnet pour chiffrer l'administration à distance.
2. **ACL et pare-feu** pour filtrer selon la source, la destination et le port.
3. **AAA** (RADIUS ou TACACS+) pour centraliser et tracer les accès.
4. **Syslog, SNMPv3 et NTP** pour la journalisation, la supervision et la synchronisation des horloges.
5. **802.1X, DHCP snooping et Dynamic ARP Inspection** pour la protection de la couche 2.

## 2. Réflexion sur la sécurité

### Les mesures mises en place sont-elles suffisantes ?
**Non, elles constituent une bonne base mais restent insuffisantes.** La segmentation, l'ACL, les mots de passe chiffrés et le compte administrateur dédié améliorent nettement la situation. Il reste toutefois :

- les switches non sécurisés (aucun mot de passe, ports inutilisés actifs, pas de sécurité de port);
- l'administration à distance non chiffrée (Telnet accepté sur les lignes VTY);
- des mots de passe de type 7 réversibles sur la console et les VTY;
- une ACL limitée au filtrage entre les deux réseaux, sans pare-feu pour l'accès externe;
- aucune journalisation ni supervision;
- aucune protection de couche 2.

**Mesures supplémentaires :**
1. Activer SSH version 2, utiliser `login local` sur les VTY et limiter l'accès VTY à un poste d'administration.
2. Désactiver les ports inutilisés; activer port security, DHCP snooping et Dynamic ARP Inspection.
3. Mettre en place AAA, Syslog et NTP.
4. Ajouter un pare-feu et un système de détection d'intrusion (IDS/IPS).
5. Ajouter une bannière d'avertissement légal, sauvegarder les configurations et mettre à jour l'IOS.

### Documents administratifs pour réduire le risque humain
- **Politique de sécurité de l'information** : règles générales, rôles et responsabilités.
- **Politique de mots de passe** : longueur, complexité, renouvellement, non-partage, authentification multifacteur.
- **Politique d'utilisation acceptable** des équipements et du réseau.
- **Politique de contrôle d'accès (moindre privilège)** : accès selon le rôle, revues périodiques, retrait lors d'un changement de poste ou d'un départ.
- **Procédure de gestion des changements** : modifications documentées, approuvées et testées.
- **Plan de réponse aux incidents** : détection, confinement, communication, reprise.
- **Plan de sauvegarde et de reprise après sinistre**, avec tests de restauration.
- **Formation et sensibilisation** : formation à l'embauche, rappels réguliers, simulations d'hameçonnage, procédure simple de signalement.
- **Ententes de confidentialité** pour les employés et les fournisseurs.
