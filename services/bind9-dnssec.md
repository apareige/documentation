# Passer un DNS BIND9 à DNSSEC

## Sommaire

1. [Contexte](#1-contexte)
2. [Variables utilisées](#2-variables-utilisées)
3. [Générer les clés ZSK et KSK](#3-générer-les-clés-zsk-et-ksk)
4. [Intégrer les clés à la zone](#4-intégrer-les-clés-à-la-zone)
5. [Signer la zone](#5-signer-la-zone)
6. [Configurer BIND9](#6-configurer-bind9)
7. [Serveur secondaire](#7-serveur-secondaire)
8. [Vérifications](#8-vérifications)
9. [Re-signer après modification](#9-re-signer-après-modification)
10. [Dépannage](#10-dépannage)

---

## 1. Contexte

DNSSEC signe les enregistrements DNS avec des clés asymétriques. Le client peut ainsi vérifier l'**authenticité** et l'**intégrité** des réponses, ce qui protège contre le cache poisoning. DNSSEC ne chiffre rien et n'apporte **aucune confidentialité**.

Deux paires de clés sont nécessaires :

| Clé | Rôle | Flag DNSKEY |
|-----|------|-------------|
| **ZSK** (Zone Signing Key) | Signe tous les enregistrements de la zone | `256` |
| **KSK** (Key Signing Key) | Signe uniquement les enregistrements DNSKEY | `257` |

Algorithme utilisé : `RSASHA256` (identifiant `008`). Le `rsasha1` des anciens tutos est obsolète et refusé par les versions récentes de BIND.

---

## 2. Variables utilisées

| Variable | Description | Exemple |
|----------|-------------|---------|
| `<domaine>` | Nom de la zone DNS | `exemple.local` |
| `<ip_dns1>` | IP du serveur DNS primaire | `192.168.1.3` |
| `<ip_dns2>` | IP du serveur DNS secondaire | `192.168.1.4` |
| `<ip_forwarder>` | Redirecteur DNS externe | `1.1.1.1` |
| `<hote>` | Un enregistrement A de la zone | `www` |
| `<tag_zsk>` | Identifiant à 5 chiffres de la ZSK | `48976` |
| `<tag_ksk>` | Identifiant à 5 chiffres de la KSK | `33155` |

---

## 3. Générer les clés ZSK et KSK

Sur le serveur DNS primaire :

```bash
mkdir -p /etc/bind/keys
cd /etc/bind/keys
```

Crée le dossier qui stockera les clés et s'y place.

**ZSK :**

```bash
dnssec-keygen -a RSASHA256 -b 1024 -n zone <domaine>
```

Génère la paire de clés de zone. `-a` = algorithme, `-b` = taille en bits, `-n zone` = clé de type zone. La commande affiche le nom de la clé : `K<domaine>.+008+<tag_zsk>`.

**KSK :**

```bash
dnssec-keygen -a RSASHA256 -b 1024 -f KSK -n zone <domaine>
```

Même chose avec `-f KSK` pour indiquer une clé de signature de clés. Affiche `K<domaine>.+008+<tag_ksk>`.

> En production, on utilise au minimum 2048 bits pour la KSK.

**Vérification :**

```bash
ls -l /etc/bind/keys
```

Chaque clé produit deux fichiers :
- `.key` : partie publique (enregistrement DNSKEY à publier dans la zone)
- `.private` : partie privée, qui ne quitte jamais le serveur

```bash
grep -H "DNSKEY" /etc/bind/keys/*.key
```

Permet de savoir quel tag correspond à quelle clé : `256` = ZSK, `257` = KSK.

---

## 4. Intégrer les clés à la zone

```bash
nano /var/cache/bind/db.<domaine>
```

Ouvre le fichier de zone non signé. Ajouter à la fin :

```
; KSK
$INCLUDE "/etc/bind/keys/K<domaine>.+008+<tag_ksk>.key"

; ZSK
$INCLUDE "/etc/bind/keys/K<domaine>.+008+<tag_zsk>.key"
```

Points importants :
- **Chemin absolu obligatoire** : un chemin relatif (`keys/...`) est résolu depuis le dossier courant et non depuis `/etc/bind`
- **Extension `.key` obligatoire** : c'est ce fichier qui contient l'enregistrement DNSKEY
- **Incrémenter le serial** du SOA (sinon le secondaire ne récupère pas la nouvelle zone)

```bash
named-checkzone <domaine> /var/cache/bind/db.<domaine>
```

Vérifie la syntaxe de la zone avant signature. Doit retourner `OK`.

---

## 5. Signer la zone

```bash
cd /var/cache/bind
dnssec-signzone -o <domaine> -t -k /etc/bind/keys/K<domaine>.+008+<tag_ksk> db.<domaine> /etc/bind/keys/K<domaine>.+008+<tag_zsk>
```

Signe la zone et génère `db.<domaine>.signed`.
- `-o` : nom de la zone (origine)
- `-t` : affiche les statistiques de signature
- `-k` : clé KSK
- puis le fichier de zone, puis la clé ZSK

Ici, **pas d'extension** `.key` sur les clés : l'outil trouve seul le `.key` et le `.private`.

Résultat attendu :

```
Zone fully signed:
Algorithm: RSASHA256: KSKs: 1 active, 0 stand-by, 0 revoked
                      ZSKs: 1 active, 0 stand-by, 0 revoked
db.<domaine>.signed
```

```bash
named-checkzone <domaine> /var/cache/bind/db.<domaine>.signed
```

Vérifie que la zone signée est valide.

---

## 6. Configurer BIND9

```bash
nano /etc/bind/named.conf.options
```

Toutes les directives doivent être **à l'intérieur** du bloc `options { }` :

```
options {
        directory "/var/cache/bind";
        forwarders { <ip_forwarder>; };
        dnssec-validation auto;
};
```

`dnssec-validation auto;` active la validation DNSSEC des réponses récursives. Ne pas utiliser `dnssec-enable yes;` : cette directive est obsolète depuis BIND 9.16 (DNSSEC est actif par défaut) et peut empêcher `named` de démarrer.

```bash
nano /etc/bind/named.conf.local
```

Faire pointer la zone vers le fichier **signé** (conserver les lignes `allow-transfer` / `notify` existantes) :

```
zone "<domaine>" {
        type master;
        file "db.<domaine>.signed";
        allow-update { none; };
};
```

```bash
named-checkconf
```

Vérifie la syntaxe de toute la configuration. Ne doit **rien** retourner.

```bash
systemctl restart bind9
systemctl status named
```

Redémarre le service et vérifie qu'il est `active (running)`.

---

## 7. Serveur secondaire

Aucune signature à faire sur le secondaire : il récupère la zone déjà signée (RRSIG + DNSKEY) par transfert de zone.

Si le serial n'a pas été incrémenté, le secondaire garde l'ancienne version non signée. Pour forcer le transfert, sur le secondaire :

```bash
rndc retransfer <domaine>
```

Redemande la zone complète au primaire, quel que soit le serial.

---

## 8. Vérifications

```bash
dig +dnssec @<ip_dns1> <domaine> SOA
```

`+dnssec` active le bit `do` (DNSSEC OK) dans la requête. La réponse doit contenir un enregistrement `RRSIG SOA` dans la section ANSWER.

```bash
dig +dnssec @<ip_dns1> <hote>.<domaine>
```

Même vérification sur un enregistrement A : on doit voir un `RRSIG A`.

```bash
dig +dnssec @<ip_dns2> <domaine> SOA
```

Vérifie que le secondaire renvoie lui aussi les signatures.

```bash
dig @<ip_dns1> <domaine> DNSKEY
```

Récupère les clés publiques de la zone : une avec le flag `256` (ZSK) et une avec le flag `257` (KSK).

> Le flag `ad` (Authenticated Data) n'apparaît pas, et c'est normal : une zone privée n'a pas de chaîne de confiance jusqu'à la racine (pas d'enregistrement DS chez un parent, pas de trust anchor).

---

## 9. Re-signer après modification

Les signatures sont valides **30 jours** par défaut. Il faut re-signer à chaque modification de la zone ou avant l'expiration.

1. Modifier `db.<domaine>` (le fichier **non signé**) et **incrémenter le serial**
2. Relancer la signature :

```bash
cd /var/cache/bind
dnssec-signzone -o <domaine> -t -k /etc/bind/keys/K<domaine>.+008+<tag_ksk> db.<domaine> /etc/bind/keys/K<domaine>.+008+<tag_zsk>
```

3. Recharger la zone sans redémarrer le service :

```bash
rndc reload <domaine>
```

Ne jamais modifier directement le fichier `.signed` : il est écrasé à chaque signature.

---

## 10. Dépannage

| Erreur | Cause | Solution |
|--------|-------|----------|
| `failed loading zone from 'db.X': file not found` | Faute de frappe dans le nom de fichier ou mauvais dossier courant | Vérifier avec `ls`, lancer depuis `/var/cache/bind` |
| `dns_master_load: db.X:12: keys/K...: file not found` | `$INCLUDE` en chemin relatif ou sans `.key` | Chemin absolu + extension `.key` |
| `Job for named.service failed` | Erreur de syntaxe : directive hors du bloc `options`, faute de frappe, directive obsolète `dnssec-enable` | `named-checkconf` puis corriger |
| Pas de `RRSIG` dans `dig` | Oubli de `+dnssec` ou `named.conf.local` pointe encore vers le fichier non signé | Ajouter `+dnssec`, vérifier `file "db.<domaine>.signed"` |
| Secondaire sans `RRSIG` | Serial non incrémenté | `rndc retransfer <domaine>` sur le secondaire |

**Commandes de diagnostic :**

```bash
named-checkconf
```

Indique le fichier et la ligne de l'erreur de configuration.

```bash
journalctl -xeu named.service
```

Affiche les logs détaillés du service en cas d'échec au démarrage.
