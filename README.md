# Module 231
## Redondance des données et dangers
Ce dépôt contient l'évaluation formative de la 3ème partie du module.

Elle se concentre sur la mise en place de plusieurs disques physique en un volume logique.

Cette partie est à différencier de la sauvegarde. L'utilisation de RAID protège des pannes matérielles, mais pas contre la suppression accidentelle, la corruption des données ou les sinistres physiques.

## Résumé comparatif

|RAID|Redondance|Perf. lecture|Perf. écriture|Capacité|Usage typique|
|---|---|---|---|---|---|
|0|❌|⬆⬆|⬆⬆|100%|Cache, vidéo|
|1|✅ 1 disque|⬆|➡|50%|OS, petits serveurs|
|5|✅ 1 disque|⬆|➡|(n-1)/n|Serveurs fichiers|
|6|✅ 2 disques|⬆|⬇|(n-2)/n|Archivage|
|10|✅ 1/paire|⬆⬆|⬆|50%|BDD, prod critique|
|50|✅ 1/groupe|⬆⬆|⬆|bonne|NAS, SAN|
|60|✅ 2/groupe|⬆⬆|➡|correcte|Datacenter|