# Mise en œuvre du SIEM Wazuh

## Table des matières

1. [Variables utilisées](#1-variables-utilisées)
2. [Préparation du serveur web SRV-WEB](#2-préparation-du-serveur-web-srv-web)
3. [Installation du serveur SRV-WAZUH](#3-installation-du-serveur-srv-wazuh)
4. [Déploiement des agents Wazuh](#4-déploiement-des-agents-wazuh)
5. [Évaluation de la configuration (SCA)](#5-évaluation-de-la-configuration-sca)
6. [Brute force SSH et réponse active](#6-brute-force-ssh-et-réponse-active)
7. [Verrouillage automatique d'un compte Linux](#7-verrouillage-automatique-dun-compte-linux)
8. [Détection d'attaques web (Nikto)](#8-détection-dattaques-web-nikto)
9. [Intégration de Suricata (NIDS)](#9-intégration-de-suricata-nids)
10. [Dépannage](#10-dépannage)

---

## 1. Variables utilisées

| Variable | Description |
|---|---|
| `<ip_srv_web>` | Adresse IP du serveur web DVWA |
| `<ip_wazuh>` | Adresse IP du serveur Wazuh |
| `<cidr>` | Masque en notation CIDR (ex : 24) |
| `<passerelle>` | Passerelle par défaut (OPNsense) |
| `<dns_1>` / `<dns_2>` | Serveurs DNS |
| `<domaine>` | Suffixe DNS de recherche |
| `<interface>` | Nom de l'interface réseau (`ip a`) |
| `<serveur_ntp>` | Serveur NTP de référence |
| `<fuseau>` | Fuseau horaire (ex : Europe/Paris) |
| `<utilisateur>` | Compte Linux ciblé par les tests |
| `<mot_de_passe>` | Nouveau mot de passe admin Wazuh |
| `<version_agent>` | Version de l'agent Wazuh (identique à celle du manager) |
| `<version_suricata>` | Version de Suricata installée |

---

## 2. Préparation du serveur web SRV-WEB

### 2.1 Fuseau horaire

```bash
timedatectl
```
Affiche l'heure, le fuseau et l'état de la synchro NTP.

```bash
timedatectl set-timezone <fuseau>
```
Change le fuseau horaire si besoin. Les horodatages des logs doivent être cohérents entre toutes les machines, sinon la corrélation dans le SIEM devient fausse.

### 2.2 Synchronisation NTP

Fichier `/etc/systemd/timesyncd.conf` :

```ini
[Time]
NTP=<serveur_ntp>
```
Définit le serveur NTP utilisé par systemd-timesyncd.

```bash
timedatectl set-ntp true
```
Active la synchronisation NTP.

```bash
systemctl restart systemd-timesyncd.service
```
Recharge le service avec la nouvelle config.

```bash
timedatectl timesync-status
```
Vérifie que la synchro avec le serveur NTP fonctionne.

### 2.3 Installation de DVWA

```bash
apt install curl
```
Installe curl, nécessaire pour récupérer le script.

```bash
bash -c "$(curl --fail --show-error --silent --location https://raw.githubusercontent.com/IamCarron/DVWA-Script/main/Install-DVWA.sh)"
```
Télécharge et lance le script d'installation (apache2, mariadb-server, php et DVWA). Garder les paramètres par défaut et valider avec Entrée sans saisir de mot de passe.

Vérification depuis un client (Kali) :

```text
http://<ip_srv_web>/DVWA
Identifiant : admin / Mot de passe : password
```
Se connecter, cliquer sur **Create / Reset Database**, puis actualiser la page.

---

## 3. Installation du serveur SRV-WAZUH

> VM Ubuntu Server 24.04, **8 Go de RAM** et **50 Go de disque** minimum.

### 3.1 Configuration IP (netplan)

Fichier `/etc/netplan/99_config.yaml` (attention à l'indentation, avec des espaces et pas de tabulations) :

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    <interface>:
      addresses:
        - <ip_wazuh>/<cidr>
      routes:
        - to: default
          via: <passerelle>
      nameservers:
        search: [<domaine>]
        addresses: [<dns_1>, <dns_2>]
```

```bash
chmod 600 /etc/netplan/99_config.yaml
```
Restreint les droits du fichier, sinon netplan affiche un avertissement.

```bash
netplan apply
```
Applique la configuration réseau.

### 3.2 Synchronisation NTP

Même procédure qu'à l'étape 2.2, avec le **même** `<serveur_ntp>`.

### 3.3 Installation all-in-one de Wazuh

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```
Télécharge l'assistant officiel et installe tout sur la même machine (indexer, manager, Filebeat et dashboard). À la fin, l'identifiant `admin` et son mot de passe s'affichent dans la console.

Accès à l'interface :

```text
https://<ip_wazuh>/
```

### 3.4 Gestion du mot de passe admin

```bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```
Affiche tous les mots de passe générés à l'installation (utile en cas de perte).

```bash
cd /usr/share/wazuh-indexer/plugins/opensearch-security/tools
bash wazuh-passwords-tool.sh -u admin -p '<mot_de_passe>'
```
Change le mot de passe du compte admin.

---

## 4. Déploiement des agents Wazuh

> Ports à autoriser sur le pare-feu entre les agents et le manager : **1514/TCP** (envoi des événements) et **1515/TCP** (enrôlement).

### 4.1 Agent Linux (Debian, SRV-WEB)

```bash
apt-get update && apt-get install gnupg apt-transport-https curl iptables
```
Installe les prérequis. iptables est indispensable pour la réponse active `firewall-drop`.

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import && chmod 644 /usr/share/keyrings/wazuh.gpg
```
Importe la clé GPG du dépôt Wazuh.

```bash
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | tee -a /etc/apt/sources.list.d/wazuh.list
apt-get update
```
Ajoute le dépôt Wazuh et met à jour la liste des paquets.

```bash
WAZUH_MANAGER="<ip_wazuh>" apt-get install wazuh-agent
```
Installe l'agent en l'enregistrant directement auprès du manager.

```bash
systemctl daemon-reload
systemctl enable wazuh-agent
systemctl start wazuh-agent
```
Active l'agent au démarrage et le lance.

### 4.2 Agent Windows (SRV-WIN1), en PowerShell admin

```powershell
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-<version_agent>-1.msi -OutFile $env:tmp\wazuh-agent.msi
msiexec.exe /i $env:tmp\wazuh-agent.msi /q WAZUH_MANAGER="<ip_wazuh>"
```
Télécharge le MSI et l'installe en mode silencieux avec l'adresse du manager.

```powershell
Start-Service wazuhsvc
```
Démarre le service de l'agent.

### 4.3 Agent OPNsense

```text
Système > Firmware > Plugins : installer os-wazuh-agent
Services > Agent Wazuh > Paramètres : renseigner <ip_wazuh>, activer, Appliquer
```
Installe le greffon officiel et le relie au manager.

### 4.4 Vérification

```text
Dashboard Wazuh > Agents : les machines doivent être en statut "Active"
```

---

## 5. Évaluation de la configuration (SCA)

### 5.1 Vulnérabilités (CVE)

```text
Dashboard > Vulnerability Detection > sélectionner un agent
```
Relever les CVE de sévérité la plus élevée (format `CVE-AAAA-NNNNNN`) puis consulter les atténuations proposées.

### 5.2 Benchmark CIS

```text
Dashboard > agent SRV-WEB > Configuration Assessment
```
Affiche le score CIS (en %), le nombre de contrôles réussis, échoués et non applicables, ainsi que la remédiation pour chaque contrôle.

### 5.3 Exemple de remédiation : AIDE

```bash
apt install aide
```
Installe AIDE (contrôle d'intégrité des fichiers), qui est exigé par un contrôle CIS.

```bash
systemctl restart wazuh-agent
```
Relance l'agent pour déclencher un nouveau scan SCA. Le contrôle doit passer en "Passed".

> Faire le tri dans les résultats : certains contrôles (apache2, cups…) visent des services dont on a réellement besoin.

---

## 6. Brute force SSH et réponse active

### 6.1 Vérifier la commande firewall-drop (manager)

Fichier `/var/ossec/etc/ossec.conf` :

```xml
<command>
  <name>firewall-drop</name>
  <executable>firewall-drop</executable>
  <timeout_allowed>yes</timeout_allowed>
</command>
```
Déclare le script qui bloque une IP via iptables sur l'agent.

### 6.2 Ajouter la réponse active

```xml
<active-response>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>5763</rules_id>
  <timeout>180</timeout>
</active-response>
```
Déclenche `firewall-drop` sur l'agent concerné quand la règle **5763** (sshd: brute force trying to get access to the system) se déclenche, et bloque l'IP pendant 180 s.

```bash
systemctl restart wazuh-manager
```
Applique la nouvelle configuration.

### 6.3 Test depuis la Kali

```bash
hydra -t 4 -l <utilisateur> -P /usr/share/wordlists/rockyou.txt.gz <ip_srv_web> ssh
```
Lance un brute force SSH avec 4 threads sur le compte cible (labo uniquement).

### 6.4 Vérification

```text
Dashboard > agent SRV-WEB > Threat Hunting > filtre : rule.id is 5763
```
L'attaque est détectée et classée **MITRE T1110 (Brute Force)**. Sans filtre, on voit l'événement "Host Blocked by firewall-drop Active Response".

```bash
ping <ip_srv_web>
```
Depuis la Kali : il ne doit plus y avoir de réponse pendant la durée du blocage.

---

## 7. Verrouillage automatique d'un compte Linux

Objectif : verrouiller le compte après **3 échecs en moins de 2 min**, puis le déverrouiller au bout de **5 min**.

### 7.1 Règle personnalisée (manager)

Fichier `/var/ossec/etc/rules/local_rules.xml` :

```xml
<group name="pam,syslog,">
  <rule id="120100" level="10" frequency="3" timeframe="120">
    <if_matched_sid>5503</if_matched_sid>
    <description>Possible password guess on $(dstuser): 3 failed logins in a short period of time</description>
    <mitre>
      <id>T1110</id>
    </mitre>
  </rule>
</group>
```
Crée une alerte de niveau 10 quand la règle **5503** (échec de connexion PAM) se déclenche 3 fois en 120 s.

### 7.2 Réponse active (manager)

Fichier `/var/ossec/etc/ossec.conf`, dans `<ossec_config>`. Vérifier que la commande existe et l'ajouter si besoin :

```xml
<command>
  <name>disable-account</name>
  <executable>disable-account</executable>
  <timeout_allowed>yes</timeout_allowed>
</command>
```

Puis ajouter :

```xml
<active-response>
  <disabled>no</disabled>
  <command>disable-account</command>
  <location>local</location>
  <rules_id>120100</rules_id>
  <timeout>300</timeout>
</active-response>
```
Verrouille le compte visé pendant 300 s quand la règle 120100 se déclenche.

```bash
systemctl restart wazuh-manager
```

### 7.3 Test sur SRV-WEB

```bash
su <utilisateur>
```
Entrer 3 fois un mauvais mot de passe.

```bash
passwd --status <utilisateur>
```
En root : le flag **L** (Locked) indique que le compte est verrouillé. Après 5 min, il repasse à **P** (Password actif) et Wazuh journalise le déverrouillage.

---

## 8. Détection d'attaques web (Nikto)

### 8.1 Collecte des logs Apache (agent SRV-WEB)

Fichier `/var/ossec/etc/ossec.conf`, à ajouter si absent (normalement ajouté automatiquement si Apache était déjà installé avant l'agent) :

```xml
<localfile>
  <log_format>apache</log_format>
  <location>/var/log/apache2/access.log</location>
</localfile>
```
Fait remonter les logs d'accès Apache au manager.

```bash
systemctl restart wazuh-agent
```

### 8.2 Scan depuis la Kali

```bash
nikto -h http://<ip_srv_web>/DVWA
```
Scanne les vulnérabilités connues du site, ce qui génère de nombreuses alertes web dans Wazuh.

### 8.3 Réponse active (manager)

Règles Wazuh par défaut utilisées (niveau 10, même IP source) :

| ID | Déclenchement |
|---|---|
| 31151 | Multiples erreurs HTTP 400 depuis la même IP |
| 31152 | Multiples tentatives d'injection SQL depuis la même IP |
| 31153 | Multiples attaques web courantes depuis la même IP |

Fichier `/var/ossec/etc/ossec.conf` :

```xml
<active-response>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>31151,31152,31153</rules_id>
  <timeout>180</timeout>
</active-response>
```
Bloque automatiquement l'IP de l'attaquant dès qu'une de ces règles se déclenche.

```bash
systemctl restart wazuh-manager
```
Relancer ensuite Nikto pour valider le blocage (vérifier dans **Threat Hunting** les IDs réellement déclenchés et les ajouter si besoin).

---

## 9. Intégration de Suricata (NIDS)

### 9.1 Installation (SRV-WEB)

```bash
apt update
apt install suricata
suricata -V
```
Installe Suricata et affiche sa version, ce qui sert pour choisir le bon jeu de règles.

### 9.2 Règles Emerging Threats

```bash
cd /tmp/ && curl -LO https://rules.emergingthreats.net/open/suricata-<version_suricata>/emerging.rules.tar.gz
```
Télécharge les règles ET Open qui correspondent à la version installée. Si la version exacte n'existe pas, prendre la plus proche dans `https://rules.emergingthreats.net/open/`.

```bash
mkdir -p /etc/suricata/rules/
tar -xvzf emerging.rules.tar.gz && mv rules/*.rules /etc/suricata/rules/
chmod 640 /etc/suricata/rules/*.rules
```
Extrait les règles, les place dans le bon répertoire et restreint leurs droits.

### 9.3 Configuration

Fichier `/etc/suricata/suricata.yaml` (modifier les clés existantes, en respectant l'indentation du fichier) :

```yaml
vars:
  address-groups:
    HOME_NET: "<ip_srv_web>"
    EXTERNAL_NET: "any"

default-rule-path: /etc/suricata/rules
rule-files:
  - "*.rules"

stats:
  enabled: yes

af-packet:
  - interface: <interface>
```
Définit le réseau protégé, le dossier et les fichiers de règles, les statistiques et l'interface à surveiller.

```bash
suricata -T -c /etc/suricata/suricata.yaml
```
Teste la configuration et le chargement des règles avant de redémarrer.

```bash
systemctl restart suricata
```

### 9.4 Envoi des alertes à Wazuh (agent SRV-WEB)

Fichier `/var/ossec/etc/ossec.conf` :

```xml
<ossec_config>
  <localfile>
    <log_format>json</log_format>
    <location>/var/log/suricata/eve.json</location>
  </localfile>
</ossec_config>
```
Fait lire à l'agent les alertes JSON produites par Suricata.

```bash
systemctl restart wazuh-agent
```

### 9.5 Tests

```bash
ping -c 30 <ip_srv_web>
```
Depuis la Kali : génère du trafic ICMP que Suricata va détecter.

```bash
tail -f /var/log/suricata/eve.json
```
Sur SRV-WEB : affiche en direct les événements Suricata.

```text
Dashboard > Threat Hunting > filtre : rule.groups:suricata
```
Affiche les alertes Suricata remontées dans Wazuh (règle 86601 « Suricata: Alert - … »).

```bash
nmap -sS <ip_srv_web>
```
Depuis la Kali : scan SYN des ports, détecté par les signatures `ET SCAN …`.

### 9.6 Réponse automatique au scan (manager)

**Étape 1 : décodeur.** Suricata écrit l'IP de l'attaquant dans `src_ip`, alors que `firewall-drop` lit le champ `srcip`. Sans ce décodeur, la réponse active échoue (« Cannot read 'srcip' from data »).

Fichier `/var/ossec/etc/decoders/local_decoder.xml` :

```xml
<decoder name="json">
  <prematch>^{\s*"</prematch>
</decoder>

<decoder name="json_child">
  <parent>json</parent>
  <regex type="pcre2">"src_ip":"([^"]+)"</regex>
  <order>srcip</order>
</decoder>

<decoder name="json_child">
  <parent>json</parent>
  <plugin_decoder>JSON_Decoder</plugin_decoder>
</decoder>
```
Copie la valeur de `src_ip` dans `srcip` tout en gardant le décodage JSON complet.

**Étape 2 : règle.** Fichier `/var/ossec/etc/rules/local_rules.xml` :

```xml
<group name="suricata,">
  <rule id="100200" level="10">
    <if_sid>86601</if_sid>
    <field name="alert.signature" type="pcre2">^ET SCAN</field>
    <description>Suricata : scan réseau détecté - $(alert.signature)</description>
    <mitre>
      <id>T1046</id>
    </mitre>
  </rule>
</group>
```
Passe en niveau 10 les alertes Suricata dont la signature commence par « ET SCAN » (T1046 = Network Service Discovery).

**Étape 3 : réponse active.** Fichier `/var/ossec/etc/ossec.conf` :

```xml
<active-response>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>100200</rules_id>
  <timeout>180</timeout>
</active-response>
```
Bloque l'IP à l'origine du scan pendant 180 s.

```bash
/var/ossec/bin/wazuh-logtest
```
Permet de coller une ligne de `eve.json` pour vérifier que `srcip` est bien décodé et que la règle 100200 matche.

```bash
systemctl restart wazuh-manager
```
Relancer le scan nmap pour valider le blocage.

### 9.7 Syntaxe d'une règle Suricata

```text
action proto src_ip src_port -> dest_ip dest_port (msg:"<message>"; content:"<chaine>"; sid:<id>;)
```
- **action** : alert, drop…
- **proto** : tcp, udp, icmp…
- **src_ip / src_port** : origine du trafic
- **dest_ip / dest_port** : destination du trafic
- **msg** : message affiché dans l'alerte
- **content** : chaîne recherchée dans la charge utile (optionnel)
- **sid** : identifiant unique de la règle

Exemple :

```text
alert tcp $EXTERNAL_NET any -> $HOME_NET 22 (msg:"SSH connection detected"; flow:to_server,established; content:"SSH-2.0-OpenSSH"; sid:100001;)
```

---

## 10. Dépannage

```bash
lvextend -r -l +100%FREE /dev/mapper/ubuntu--vg-ubuntu--lv
```
Étend le volume logique Ubuntu à tout l'espace libre et redimensionne le système de fichiers (cas fréquent sous VMware Workstation).

```bash
cd /var/ossec/bin
./manage_agents
```
Outil interactif du manager pour lister ou supprimer un agent.

```bash
tail -f /var/ossec/logs/ossec.log
```
Affiche les logs du manager ou de l'agent (erreurs de connexion, config XML invalide…).

```bash
tail -f /var/ossec/logs/active-responses.log
```
Sur l'agent : trace l'exécution des réponses actives (firewall-drop, disable-account).
