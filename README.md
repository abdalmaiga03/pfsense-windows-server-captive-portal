🛡️ Infrastructure Réseau Hybride : pfSense & Windows Server 2022 (RADIUS)
📝 Présentation du projet
Projet de fin de cycle (Licence) validé avec une note de 17/20. Ce projet démontre la mise en place d'une architecture réseau professionnelle combinant la puissance de pfSense pour la sécurité périmétrique et la robustesse de Windows Server 2022 pour la gestion d'identité.
🛠️ Stack Technique & Expertise
• Sécurité & Routage : pfSense (Firewalling, Portail Captif).
• Gestion d'Identité : Windows Server 2022 (Rôle NPS / RADIUS).
• Virtualisation : Oracle VM VirtualBox.
• Protocoles : RADIUS (UDP 1812/1813), DHCP, DNS, LAN/WAN.
🚀 Réalisations Techniques
• Intégration Hybride : Configuration de pfSense pour déléguer l'authentification du portail captif au serveur Windows via le protocole RADIUS.
• Services Windows Server 2022 : Installation et configuration des services de stratégie réseau (NPS) pour valider les accès.
• Sécurisation des Flux : Segmentation du réseau pour isoler le serveur de gestion du trafic utilisateur.
• Authentification Centralisée : Gestion unique des comptes utilisateurs permettant une traçabilité complète des accès Internet.
📐 Architecture du Projet
[ WAN (Internet) ] 
       |
[ pfSense (Portail Captif) ] <--- Protocol RADIUS ---> [ Windows Server 2022 ]
       |                                              (NPS / Database Users)
       |
[ Clients (Windows/Linux) ]
