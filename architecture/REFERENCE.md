# Architecture conceptuelle OSEF Digital Twin

Un jumeau numérique n'est pas un simple rendu 3D. L'actif réel est représenté par un état numérique relié à des observations, dont la fraîcheur et la provenance doivent être observées. Un simulateur calcule un scénario à partir d'hypothèses; les résultats ne sont pas des prédictions garanties.

```mermaid
flowchart TD
  A[Actifs et processus réels] --> B[Connecteurs et collecte MQTT / OPC UA / API]
  B --> C[Modèles d'actifs Ditto / BaSyx / NGSI-LD]
  B --> D[Historique des observations]
  N[Inventaire et contexte NetBox / SIG / BIM] --> C
  C --> E[Simulation et optimisation]
  D --> E
  E --> F[Scénarios et analyse]
  C --> F
  F --> G[Décision humaine]
```

Candidats : Mosquitto ou connecteur OPC UA; Ditto pour IoT, BaSyx pour industriel, Orion-LD/Scorpio pour contexte; moteurs SimPy/OpenModelica/OpenFOAM/SUMO selon le besoin; Grafana/ParaView/CesiumJS selon le rendu. Choix non définitifs; aucune intégration native supposée.

## Sécurité et maîtrise
- Prototype en lecture seule et données synthétiques ou autorisées; pas de commande d'équipement réel ni connexion production sans validation.
- Séparation réseau OT/IT, authentification et autorisation par actif, chiffrement, rotation des secrets, journalisation et sauvegarde.
- Horodatage, unités, provenance, version des modèles, qualité des signaux, traitement des valeurs manquantes, erreurs et latences.
- Scénarios de référence calibrés, validation indépendante, paramètres et graines aléatoires enregistrés, analyses de sensibilité.
- Modèles/simulations sous Git, PR-only, test reproductible, SBOM, licences, critères d'acceptation. Aucun résultat réel sans données terrain et validation métier.

## MVP datacenter (DT-LAB-003)
Inventaire synthétique NetBox, télémétrie simulée, moteur de capacité (CloudSim Plus/SimGrid à comparer) et tableau de bord. Comparer scénario nominal, augmentation de charge et perte simulée d'un hôte. Vérifier cohérence des unités et capacité; distinguer estimation IT et simulation thermique (DT-LAB-007). Ne jamais déployer de scénarios sur une infrastructure client réelle sans autorisation.
