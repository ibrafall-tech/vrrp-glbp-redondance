# VRRP et GLBP — redondance de passerelle

Étude de deux protocoles de haute disponibilité de la passerelle par défaut :
- **VRRP**, standard actif-passif ;
- **GLBP**, propriétaire Cisco, actif-actif.

Les deux ont été mis en pratique sur GNS3.

## Contexte
Module Routage avancé et optimisation des performances réseaux, Master 2 SRT (ESP/UCAD), 2025-2026. Encadrante : Mme Polle.

## Ce qui a été fait
- **VRRP** : historique (VRRPv2, VRRPv3 / RFC 5798), routeur virtuel, élection du MASTER, préemption, temporisateurs, suivi d'interface (object tracking), configuration Cisco IOS.
- **GLBP** : limites des protocoles actif-passif, rôles AVG et AVF, distribution des adresses MAC virtuelles, algorithmes de répartition (round-robin, weighted, host-dependent).
- **Labs GNS3** : deux routeurs et deux PC pour chaque protocole. La partie pratique GNS3 a été réalisée par Mahamat Hamit Amir.

## Résultats
- **VRRP** : basculement automatique quand le lien montant tombe. Le suivi d'interface fait passer la priorité du MASTER de 200 à 90.
- **GLBP** : répartition actif-actif vérifiée dans la table ARP des PC. L'un résout la passerelle avec la MAC virtuelle `…:01` (R1), l'autre avec `…:02` (R2).

## Ce que j'en retiens
VRRP convient aux environnements multi-constructeurs. GLBP exploite tous les routeurs à la fois, mais il est réservé aux équipements Cisco.

## Contenu
- `docs/` : rapport (23 pages) et présentation.

## Co-auteurs
Ibrahima Fall, Mahamat Hamit Amir.

## Licence
Contenu rédactionnel — tous droits réservés.
