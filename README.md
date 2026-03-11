Challenge GLPI-Swarm
Déploiement de GLPI en haute disponibilité sur un cluster Docker Swarm.

Objectifs validés
Initialisation du mode Swarm.

Déploiement de la stack via Portainer.

Mise en place de 3 replicas pour le service GLPI.

Configuration d'un replica unique pour MariaDB avec contrainte de placement sur le manager.

Architecture
Orchestrateur : Docker Swarm.

Load Balancing : Ingress (routage automatique entre les replicas).

Tolérance aux pannes : Test de suppression de conteneur validé (auto-healing).

Commandes clés
Initialisation : docker swarm init

Vérification : docker service ls et docker service ps glpi-swarm_glpi
