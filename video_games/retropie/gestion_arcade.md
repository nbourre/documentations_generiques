# Gestion de la borne d'arcade

Documentation opérationnelle pour administrer la borne d'arcade (RetroPie + Godot Engine), automatiser le dépôt des jeux étudiants et migrer l'infrastructure sans transporter les projets.

- [Gestion de la borne d'arcade](#gestion-de-la-borne-darcade)
  - [Structure centralisée (`arcade-infra`)](#structure-centralisée-arcade-infra)
  - [Dépôt des jeux étudiants (SFTP + Cron)](#dépôt-des-jeux-étudiants-sftp--cron)
  - [Versions de Godot Engine](#versions-de-godot-engine)
  - [Redémarrer EmulationStation](#redémarrer-emulationstation)
  - [Sauvegarde et migration vers un autre PC](#sauvegarde-et-migration-vers-un-autre-pc)

## Structure centralisée (`arcade-infra`)

Toute la logique d'administration et les configurations (sans les `.pck` ni les exécutables Godot) sont regroupées dans le dépôt Git `/home/prof/arcade-infra/` :

- `/home/prof/scripts` → lien symbolique vers `/home/prof/arcade-infra/scripts`
- `/scripts/update_web_roms.sh` → lien symbolique vers `/home/prof/arcade-infra/scripts/update_web_roms.sh`
- `/home/prof/move_pck_files.sh` → wrapper fixe (pour `sudoers`) qui délègue à `/home/prof/arcade-infra/scripts/move_pck_files.sh`
- `config/` → instantanés de la crontab, de `emulators.cfg`, de la configuration SFTP (`sshd_config.d/`) et des règles `sudoers.d/`
- `db/system_changes.sql` → export texte de la base SQLite `/home/prof/.local/share/system_changes.db` (`/home/prof/scripts/system-log`)

## Dépôt des jeux étudiants (SFTP + Cron)

1. Les étudiants déposent leurs fichiers `.pck` en SFTP avec le compte `etd` (chrooté dans `/home/etd/ftp`, dossier d'upload `/home/etd/ftp/upload`).
2. Chaque minute, la tâche cron `/home/prof/move_pck_files.sh` :
   - Normalise le nom du `.pck` via `rename_pck.py --normalize-name` vers le format standard `AXX - Titre.pck` (ou `HXX - Titre.pck`) ;
   - Déplace le fichier vers `/home/prof/RetroPie/roms/godot-engine/` ;
   - Appelle `ensure_godot.py --pck` pour vérifier si la version de Godot requise par le `.pck` est installée (et la télécharge au besoin).

## Versions de Godot Engine

Dans `/opt/retropie/configs/godot-engine/emulators.cfg`, le lanceur par défaut est `godot-engine-auto`, qui exécute `/home/prof/scripts/godot_launcher.py %ROM%` :

1. `godot_launcher.py` lit l'en-tête `GDPC` du fichier `.pck` pour détecter la version exacte de Godot (`major.minor.patch`).
2. Il sélectionne automatiquement l'exécutable compatible dans `/home/prof/Apps/` ou `/opt/retropie/emulators/godot-engine/`.
3. Si la version manque, `ensure_godot.py` télécharge la release officielle Linux `x86_64` depuis GitHub dans `/home/prof/Apps/godot_<version>.x86_64`.

Commandes utiles :

```bash
# Vérifier ou pré-installer une version précise
~/scripts/ensure_godot.py 4.9 --dry-run
~/scripts/ensure_godot.py 4.7.2

# Vérifier à partir d'un fichier .pck
~/scripts/ensure_godot.py --pck "/home/prof/RetroPie/roms/godot-engine/MonJeu.pck"

# Simuler la normalisation des noms dans le dossier ROMs
~/scripts/rename_pck.py --dry-run
```

## Redémarrer EmulationStation

- **En ligne de commande :**
  ```bash
  ~/scripts/restart_es.sh
  ```
  Le script crée `/tmp/es-restart` et cible le binaire `/opt/retropie/supplementary/emulationstation/emulationstation` afin que la boucle RetroPie (`emulationstation.sh`) le relance proprement dans la session graphique active.
- **Via le dépôt SFTP étudiant :**
  Déposer un fichier vide nommé `restart.txt` dans `/home/etd/ftp/upload/`. Le cron le détecte dans la minute, le supprime et déclenche le redémarrage d'EmulationStation.

## Sauvegarde et migration vers un autre PC

### Créer un backup léger (sans les projets ni les binaires Godot)

```bash
# Archive uniquement scripts + configs + dump SQLite (~16 Ko)
~/arcade-infra/backup_infra.sh

# Inclure aussi les gamelist.xml (favoris / compteurs de parties, sans les .pck)
~/arcade-infra/backup_infra.sh --with-gamelists
```

Les archives sont créées dans `/home/prof/backups/`. Vous pouvez également pousser `/home/prof/arcade-infra/` sur un dépôt Git privé après avoir exécuté `~/arcade-infra/sync_infra.sh`.

### Déployer sur un nouveau système Ubuntu / RetroPie

1. Cloner ou décompresser `arcade-infra` dans `/home/prof/arcade-infra`.
2. Exécuter le script d'installation (ajoutez `--with-godot` pour pré-télécharger les versions Godot `4.3`, `4.5.1` et `4.7.2`) :
   ```bash
   sudo ~/arcade-infra/install.sh --with-godot
   ```
3. Définir le mot de passe du compte étudiant SFTP :
   ```bash
   sudo passwd etd
   ```
4. *(Si besoin)* Copier séparément les jeux depuis `/home/prof/RetroPie/roms/` ou restaurer uniquement l'archive `arcade-gamelists-*.tar.gz`.
