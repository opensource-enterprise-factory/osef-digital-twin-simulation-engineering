# Backlog Labs 2027 — 12 projets candidats

Aucun Lab n'est exécuté ni affecté. Niveaux proposés, technologies à qualifier; données synthétiques par défaut. Les 6 Labs initialement proposés sont conservés, puis 6 extensions.

## DT-LAB-001 — IoT Digital Twin
- Niveau : Débutant
- Technologies candidates : Ditto, Mosquitto, Node-RED
- Données : Capteur fictif température/état
- Travail : Publier télémétrie, synchroniser actif, simuler perte de connexion.
- Critères d'acceptation : État, horodatage et détection données obsolètes vérifiables; reprise après reconnexion.
- Offre : DT-001.
- Obligatoire : architecture, instructions reproductibles, paramètres/version, résultats, limitations, tests, licences/SBOM, démonstration, piste upstream, relecture PR.
- Statut : PROPOSÉ — responsable non désigné.

## DT-LAB-002 — Industrial Digital Twin
- Niveau : Intermédiaire
- Technologies candidates : BaSyx, open62541/Milo, OpenModelica
- Données : Machine virtuelle et mesures synthétiques
- Travail : Créer AAS, sous-modèle documenté, importer ou relier simulation.
- Critères d'acceptation : API AAS et unités contrôlées; lecture OPC UA simulée; modèle versionné.
- Offre : DT-002.
- Obligatoire : architecture, instructions reproductibles, paramètres/version, résultats, limitations, tests, licences/SBOM, démonstration, piste upstream, relecture PR.
- Statut : PROPOSÉ — responsable non désigné.

## DT-LAB-003 — Datacenter Digital Twin
- Niveau : Intermédiaire
- Technologies candidates : NetBox Community, SimGrid/CloudSim Plus, Grafana OSS
- Données : Inventaire et charge fictifs
- Travail : Modéliser capacité et comparer charge + panne d'un hôte.
- Critères d'acceptation : Inventaire, hypothèses, trois scénarios reproductibles et écarts de capacité.
- Offre : DT-003.
- Obligatoire : architecture, instructions reproductibles, paramètres/version, résultats, limitations, tests, licences/SBOM, démonstration, piste upstream, relecture PR.
- Statut : PROPOSÉ — responsable non désigné.

## DT-LAB-004 — Smart Farm Digital Twin
- Niveau : Intermédiaire
- Technologies candidates : FROST-Server, AquaCrop-OSPy/PCSE, ChirpStack (si matériel)
- Données : Météo, sol et culture synthétiques
- Travail : Relier capteurs simulés et modèle culture-eau; comparer irrigation.
- Critères d'acceptation : Bilan eau explicite, hypothèses et sensibilité; aucune prescription réelle.
- Offre : DT-004.
- Obligatoire : architecture, instructions reproductibles, paramètres/version, résultats, limitations, tests, licences/SBOM, démonstration, piste upstream, relecture PR.
- Statut : PROPOSÉ — responsable non désigné.

## DT-LAB-005 — Urban Digital Twin
- Niveau : Intermédiaire
- Technologies candidates : SUMO, QGIS/PostGIS, Orion-LD/Scorpio, CesiumJS
- Données : Réseau urbain synthétique ou ouvert/licencié
- Travail : Simuler deux scénarios de circulation et afficher géospatial.
- Critères d'acceptation : Mesures comparables (durée/flux), données et licences documentées.
- Offre : DT-005.
- Obligatoire : architecture, instructions reproductibles, paramètres/version, résultats, limitations, tests, licences/SBOM, démonstration, piste upstream, relecture PR.
- Statut : PROPOSÉ — responsable non désigné.

## DT-LAB-006 — Business Process Simulation
- Niveau : Débutant
- Technologies candidates : SimPy, OR-Tools, PM4Py (si licence approuvée)
- Données : Horodatages fictifs de traitement
- Travail : Modéliser file d'attente et ressources, comparer scénarios.
- Critères d'acceptation : Débit, temps attente et utilisation avec hypothèses et reproductibilité.
- Offre : DT-006.
- Obligatoire : architecture, instructions reproductibles, paramètres/version, résultats, limitations, tests, licences/SBOM, démonstration, piste upstream, relecture PR.
- Statut : PROPOSÉ — responsable non désigné.

## DT-LAB-007 — Data Center Cooling Simulation
- Niveau : Avancé
- Technologies candidates : OpenFOAM, EnergyPlus, ParaView
- Données : Géométrie et charge thermique fictives
- Travail : Construire maillage, paramètres de flux/thermique, comparer scénarios.
- Critères d'acceptation : Bilan thermique, contrôle convergence/maillage, validation domaine exigée.
- Offre : DT-003.
- Obligatoire : architecture, instructions reproductibles, paramètres/version, résultats, limitations, tests, licences/SBOM, démonstration, piste upstream, relecture PR.
- Statut : PROPOSÉ — responsable non désigné.

## DT-LAB-008 — Payment System Capacity Simulation
- Niveau : Intermédiaire
- Technologies candidates : SimPy, Apache Kafka (événements synthétiques)
- Données : Transactions fictives et temps de traitement
- Travail : Comparer normal/pic/indisponibilité simulée.
- Critères d'acceptation : Latences percentiles, files, débit, hypothèses; aucune donnée client ou carte.
- Offre : DT-009.
- Obligatoire : architecture, instructions reproductibles, paramètres/version, résultats, limitations, tests, licences/SBOM, démonstration, piste upstream, relecture PR.
- Statut : PROPOSÉ — responsable non désigné.

## DT-LAB-009 — Water Distribution Digital Twin
- Niveau : Intermédiaire
- Technologies candidates : EPANET, SWMM (extension drainage)
- Données : Réseau fictif de conduites et demandes
- Travail : Comparer pression et niveaux selon scénarios de demande.
- Critères d'acceptation : Unités, bilan hydraulique et limites de calibration documentées.
- Offre : DT-007.
- Obligatoire : architecture, instructions reproductibles, paramètres/version, résultats, limitations, tests, licences/SBOM, démonstration, piste upstream, relecture PR.
- Statut : PROPOSÉ — responsable non désigné.

## DT-LAB-010 — Smart Energy Grid Simulation
- Niveau : Avancé
- Technologies candidates : pandapower/OpenDSS, HELICS
- Données : Réseau électrique fictif
- Travail : Calculer flux et comparer charges ou défaillances simulées.
- Critères d'acceptation : Résultats reproductibles, contrôles de convergence et revue experte.
- Offre : DT-008.
- Obligatoire : architecture, instructions reproductibles, paramètres/version, résultats, limitations, tests, licences/SBOM, démonstration, piste upstream, relecture PR.
- Statut : PROPOSÉ — responsable non désigné.

## DT-LAB-011 — Robotics Simulation
- Niveau : Avancé
- Technologies candidates : Gazebo Sim, Project Chrono (comparatif)
- Données : Robot virtuel, environnement fictif
- Travail : Simuler capteurs et trajectoires en environnement virtuel.
- Critères d'acceptation : Test répétable avec métrique d'écart et limites modèle physique.
- Offre : DT-002.
- Obligatoire : architecture, instructions reproductibles, paramètres/version, résultats, limitations, tests, licences/SBOM, démonstration, piste upstream, relecture PR.
- Statut : PROPOSÉ — responsable non désigné.

## DT-LAB-012 — BIM & Building Digital Twin
- Niveau : Avancé
- Technologies candidates : IfcOpenShell, FreeCAD/Blender, EnergyPlus/OpenStudio
- Données : Modèle IFC synthétique
- Travail : Lire propriétés et lier un scénario énergétique.
- Critères d'acceptation : Traçabilité IFC -> paramètres énergie, résultats comparatifs et limites.
- Offre : DT-003/DT-005.
- Obligatoire : architecture, instructions reproductibles, paramètres/version, résultats, limitations, tests, licences/SBOM, démonstration, piste upstream, relecture PR.
- Statut : PROPOSÉ — responsable non désigné.

## Définition de terminé
Démonstration non fictive, dépôt reproductible, preuve d'exécution, validation des critères, revue pair et revue métier si nécessaire. Un résultat de simulation n'est pas une conclusion sur un système réel sans validation, ni une garantie commerciale. Avant ouverture d'issues, rechercher l'identifiant exact pour éviter les doublons.
