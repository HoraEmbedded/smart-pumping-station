# Smart Pumping Station

J'ai conçu une station à deux pompes qui maintient un réservoir entre deux niveaux. Un Siemens S7-1200 alterne la pompe de service, bascule sur la pompe de secours en cas de défaut et transmet l'état de la station à WinCC. J'ai testé la commande et la chaîne de données sur un banc PLCSIM et WinCC.

[English](README.md) · [Vidéo de démonstration](https://youtu.be/cKYuNFylUhU) · [Rapport technique (PDF)](08_report/report_final.pdf)

![Vue générale de la station dans WinCC](04_hmi/screens/overview.png)

## Fonctionnement

L'automate démarre la pompe prioritaire au niveau bas et l'arrête au niveau haut. La priorité change après un cycle normal. Lors d'un essai de recette, un défaut a été provoqué sur la pompe en marche. La pompe de secours a pris le relais et WinCC a affiché l'alarme. Un collecteur OPC UA en lecture seule enregistre les signaux exploités par le tableau de bord et les règles de détection. Chaque alerte indique les valeurs mesurées et le seuil franchi.

| Résultat | Preuve |
| --- | --- |
| **48 exigences reliées à 69 essais consignés** | [Matrice de traçabilité](01_requirements/requirements_traceability_matrix.csv) et [bilan des essais](06_tests/test_report_final.md) |
| **Cinq écrans WinCC et 13 alarmes configurées** | [Guide opérateur](04_hmi/operator_guide.md) et [matrice d'alarmes](02_design/alarm_matrix.csv) |
| **Six jeux de données et six règles de détection explicables** | [Données](05_iiot_data/datasets/README.md), [aperçu du tableau de bord](08_report/images/dashboard_live.png) et [résultats de détection](05_iiot_data/anomaly_results.md) |

## Consulter ou reprendre le projet

- [Sources automate et notes TIA Portal](03_plc/notes_tia_portal.md) · [Schéma de procédé](02_design/diagrams/pid_simplified.pdf) · [Liste des E/S](02_design/io_list.csv)
- [Architecture de données](docs/data_architecture.md) · [Indicateurs](docs/kpi_definitions.md) · [Registre des défauts](06_tests/defect_log.md)
- [Guide de démarrage](docs/runbook.md) · [Version v1.0.0](https://github.com/HoraEmbedded/smart-pumping-station/releases/tag/v1.0.0) · [Dépannage](TROUBLESHOOTING.md)

[Licence MIT](LICENSE)
