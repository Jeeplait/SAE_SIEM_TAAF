# SIEM pour les TAAF

Projet étudiant de BUT Réseaux & Télécommunications (parcours Cybersécurité). On a monté une supervision de sécurité pour une infrastructure fictive des Terres australes et antarctiques françaises, avec Wazuh pour centraliser les alertes et Falco pour détecter les comportements suspects sur les machines.

Le scénario est inventé pour le cours. Le dépôt contient la configuration, les dashboards, un script de simulation d'attaque et les deux rapports.

## Architecture

| Machine | Adresse | Rôle |
|---|---|---|
| pfSense | 192.168.5.1 (LAN) | Pare-feu, accès VPN WireGuard |
| SRV-PROXMOX | | Hyperviseur qui héberge les VM |
| TAAF-CADDY-001 | 192.168.5.5 | Reverse proxy Caddy |
| TAAF-DOCKER-001 | 192.168.5.4 | Nextcloud et PostgreSQL en conteneurs, Falco |
| TAAF-MONITORING-001 | 192.168.5.3 | Grafana, Prometheus, Loki, Alloy, InfluxDB, Falco |
| TAAF-WAZUH-001 | 192.168.5.6 | Serveur Wazuh |

## Contenu du dépôt

```
.
├── config/
│   ├── Caddy/              Caddyfile
│   ├── Monitoring/         docker-compose.yml, .env.example, config.alloy,
│   │                       loki-config.yaml, prometheus.yml
│   ├── falco/              règles Nextcloud, PostgreSQL et système
│   ├── scripts/            setup_initial_server.sh, tools-install.sh,
│   │                       taaf_simulation.sh, DOCUMENTATION.md
│   └── wazuh/              local_rules.xml, falco-rules.xml, pfsense-rules.xml,
│                           proxmox-rules.xml, integrations/, DOCUMENTATION.md
├── dashboards/             grafana-falco-security.json, Proxmox.json,
│                           pfSense System Dashboard.json, wazuh-taaf-security.ndjson
├── dossier-architecture/   main.typ, main.pdf, template/
└── rapport-incident/       incident-analysis.typ, incident-analysis.pdf
```

Les trois fichiers `.json` sont des dashboards Grafana. Le fichier `.ndjson` est un export pour le tableau de bord Wazuh.

## Le scénario simulé

L'incident s'appelle TAAF-2025-001. Il vise le conteneur `taaf_nextcloud`. Le script `config/scripts/taaf_simulation.sh` joue les étapes en une vingtaine de secondes :

1. `whoami` dans le conteneur
2. lecture de `/etc/passwd`
3. création de `malicious.php` dans le dossier config de Nextcloud
4. dépôt d'un webshell `shell.php`
5. suppression des deux fichiers

Falco remonte les événements. Wazuh les classe avec les règles 100650 à 100660. Pour retrouver les alertes, on filtre avec `rule.groups: "taaf_incident"`.

Le détail de l'analyse est dans le rapport d'incident (voir plus bas).

## Lancer la partie Monitoring

Depuis la racine du dépôt :

```bash
cd config/Monitoring
cp .env.example .env
# Ouvrir .env et renseigner GRAFANA_ADMIN_PASSWORD
docker compose up -d
```

Quelques points à adapter avant de lancer :

- Dans `config.alloy`, les blocs Prometheus, Grafana et Loki utilisent des identifiants de conteneurs écrits en dur. Ils ne correspondent pas à une autre machine. Il faut les remplacer par ceux de votre `docker ps`.
- Dans `config.alloy`, les logs Falco sont lus dans `/var/log/remote/TAAF-DOCKER-001/falco.log` et `/var/log/remote/TAAF-MONITORING-001/falco.log`. Ces fichiers viennent de rsyslog. Le dossier `/var/log/remote` doit exister sur l'hôte.
- `docker-compose.yml` monte un dossier `grafana/provisioning` qui n'est pas dans le dépôt. Il faut le créer, ou ajouter les sources de données à la main dans Grafana.
- `GF_SERVER_ROOT_URL` est réglé sur `http://grafana.monitor.local`. Cette adresse est à remplacer par celle que vous utilisez.
- Les ports sont publiés sur toutes les interfaces : Grafana (3000), Prometheus (9090), Loki (3100), Alloy (12345), InfluxDB (8086).

## Attention

Ce dépôt est une maquette de laboratoire. Lisez les scripts avant de les lancer.

- `taaf_simulation.sh` lance des commandes d'attaque dans le conteneur `taaf_nextcloud` et crée un webshell, même s'il est supprimé à la fin. Ne le lancez pas sur une vraie instance.
- `setup_initial_server.sh` crée un utilisateur avec `sudo` sans mot de passe. Il modifie aussi la configuration SSH et le fuseau horaire. Ne le lancez pas sur un serveur qui sert à autre chose qu'à ce projet.

## Documents

- [Dossier d'architecture (PDF)](dossier-architecture/main.pdf) : source `dossier-architecture/main.typ`
- [Rapport d'incident (PDF)](rapport-incident/incident-analysis.pdf) : source `rapport-incident/incident-analysis.typ`

Dans le dossier d'architecture, il y a aussi la description des règles et des flux de logs.

Les schémas et les captures sont dans les PDF. Les images d'origine ne sont pas dans le dépôt, donc les fichiers `.typ` ne se compilent pas tels quels.

## Auteurs

- Johan Lebon
- Jeremie Montegu

## Contexte

Projet réalisé dans le cadre de la SAÉ5.Cyber.03, en BUT 3 Réseaux & Télécommunications, parcours Cybersécurité, à l'IUT de La Réunion (année 2025-2026). Il est destiné à un usage pédagogique uniquement.

Consignes de la SAÉ : [SAÉ SIEM - Consignes](https://formation.kodetis.com/formation/observabilite/siem/consignes-sae-siem/)
