# PowerShell : scripting, DHCP et Active Directory

## Sommaire

1. [Politique d'exécution](#1-politique-dexécution)
2. [Scripts de base (TP3)](#2-scripts-de-base-tp3)
3. [Exploiter un fichier CSV (TP3)](#3-exploiter-un-fichier-csv-tp3)
4. [Préparer un Server Core (TP4)](#4-préparer-un-server-core-tp4)
5. [Installer AD DS et promouvoir le DC (TP4)](#5-installer-ad-ds-et-promouvoir-le-dc-tp4)
6. [Installer et configurer DHCP (TP4)](#6-installer-et-configurer-dhcp-tp4)
7. [Administration à distance (TP4)](#7-administration-à-distance-tp4)
8. [Commandes Active Directory de base (TP5)](#8-commandes-active-directory-de-base-tp5)
9. [Import CSV vers l'AD (TP5)](#9-import-csv-vers-lad-tp5)
10. [Dossiers personnels et droits NTFS (TP5)](#10-dossiers-personnels-et-droits-ntfs-tp5)
11. [Nettoyage de l'environnement (TP5)](#11-nettoyage-de-lenvironnement-tp5)
12. [Récapitulatif des cmdlets](#12-récapitulatif-des-cmdlets)

---

## 1. Politique d'exécution

```powershell
Get-ExecutionPolicy
```
Affiche la politique en cours. Par défaut sur un poste client : `Restricted` (aucun script autorisé).

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope LocalMachine
```
Autorise les scripts créés localement ; les scripts téléchargés doivent être signés. À lancer en administrateur.

| Politique | Effet |
|---|---|
| `Restricted` | Aucun script |
| `AllSigned` | Uniquement les scripts signés |
| `RemoteSigned` | Scripts locaux OK, scripts distants signés |
| `Unrestricted` | Tout passe |

```powershell
.\<script>.ps1 <argument1> <argument2>
```
Lance un script depuis le dossier courant. Les arguments arrivent dans `$args[0]`, `$args[1]`, etc.

---

## 2. Scripts de base (TP3)

### Chercher un fichier dans une arborescence

```powershell
$cherche   = $args[0]
$dossier   = $args[1]
$nbDossier = 0

Write-Output "Recherche du fichier $cherche dans $dossier"
Get-ChildItem -Path $dossier -Recurse -ErrorAction SilentlyContinue |
    Where-Object { $_.Name -eq $cherche } |
    ForEach-Object {
        Write-Host "Le fichier $cherche est dans $($_.DirectoryName)"
        $nbDossier++
    }
Write-Host -ForegroundColor Yellow "Le fichier $cherche est présent dans $nbDossier dossier(s)"
```
Utilisation : `.\chercheFichier.ps1 <nom_fichier> <dossier>`

- `-Recurse` : parcourt tous les sous-dossiers.
- `-ErrorAction SilentlyContinue` : masque les erreurs d'accès refusé.
- `|` (pipe) : envoie les objets de la commande de gauche à celle de droite.
- `Where-Object` : filtre ; `$_` = l'objet courant dans le pipe.
- `ForEach-Object` : exécute un bloc sur chaque objet reçu.

### Calculer le volume d'un dossier (fichiers > 1 Mo)

```powershell
$dossier = $args[0]
Write-Host "Calcul en cours sur $dossier"
Get-ChildItem -Path $dossier -Recurse -File -Force -ErrorAction SilentlyContinue |
    Where-Object { $_.Length -gt 1MB } |
    Measure-Object -Property Length -Sum |
    ForEach-Object {
        $total = $_.Sum / 1MB
        Write-Host -ForegroundColor Yellow ("Le dossier $dossier contient {0:#,##0.0} Mo" -f $total)
    }
```
- `-File` : ne garde que les fichiers (remplace le filtre `PSIsContainer`).
- `-Force` : inclut les fichiers cachés/système.
- `Measure-Object -Property Length -Sum` : additionne la taille (en octets) de tous les fichiers.
- `/ 1MB` : conversion octets → Mo (`1MB` = 1 048 576).
- `{0:#,##0.0}` avec `-f` : formatage du nombre avec séparateur de milliers et 1 décimale.

> 💡 Le script d'origine utilisait `$_PsisContainer` (sans point) : la propriété n'était jamais lue, le filtre ne servait à rien.

### Condition et boucle (choix de couleur)

```powershell
$listeCouleurs = @("Black","DarkBlue","DarkGreen","DarkCyan","DarkRed","DarkMagenta",
                   "DarkYellow","Gray","DarkGray","Blue","Green","Cyan","Red","Magenta","Yellow","White")
$couleur = ""

while ($couleur -ne "stop") {
    $couleur = Read-Host "Saisissez une couleur (stop pour quitter)"
    if ($couleur -eq "stop") { break }

    if ($listeCouleurs -contains $couleur) {
        Write-Host -ForegroundColor $couleur "Vous avez demandé à écrire en $couleur"
    }
    else {
        Write-Host "La couleur $couleur n'existe pas."
    }
}
```
- `@(...)` : déclare un tableau.
- `while (...) { }` : répète tant que la condition est vraie.
- `Read-Host` : demande une saisie à l'utilisateur.
- `-contains` : teste si la valeur est dans le tableau (insensible à la casse). Plus fiable que `-match`, qui accepte des bouts de mots.

---

## 3. Exploiter un fichier CSV (TP3)

Colonnes du fichier : `id;username;email;firstname;lastname;Phone1;phone2;Function;Agency;country`

```powershell
Import-Csv -Path "<fichier.csv>" -Delimiter ";" -Encoding UTF8
```
Lit le CSV ; chaque ligne devient un objet dont les propriétés sont les en-têtes de colonnes. `-Encoding UTF8` évite les accents cassés sous PowerShell 5.1.

```powershell
Import-Csv -Path "<fichier.csv>" -Delimiter ";" -Encoding UTF8 | Format-Table
```
Affiche le contenu sous forme de tableau plutôt qu'en liste.

```powershell
Import-Csv -Path "<fichier.csv>" -Delimiter ";" -Encoding UTF8 |
    Where-Object { $_.Function -match "<service>" } | Format-Table
```
Ne garde que les lignes d'un service donné.

### Script : affichage coloré + dossier par agence et par personne

```powershell
$racine = "<dossier_racine>"   # ex : D:\

Import-Csv -Path "<fichier.csv>" -Delimiter ";" -Encoding UTF8 | ForEach-Object {
    $prenom = $_.firstname
    $nom    = $_.lastname

    # Trigramme : 1re lettre prénom + 1re lettre nom + dernière lettre nom
    $trigramme = ($prenom.Substring(0,1) + $nom.Substring(0,1) + $nom.Substring($nom.Length - 1, 1)).ToLower()

    $couleur = switch ($_.Function) {
        "INFORMATIQUE" { "Cyan" }
        "CONSEIL"      { "Red" }
        "COMPTABLE"    { "Yellow" }
        "SOCIAL"       { "Blue" }
        default        { "White" }
    }
    Write-Host -ForegroundColor $couleur "$prenom $nom ($($trigramme.ToUpper())) $($_.Phone1)"

    $dossierPerso = Join-Path (Join-Path $racine $_.Agency) "fic_$trigramme"
    if (-not (Test-Path $dossierPerso)) {
        New-Item -Path $dossierPerso -ItemType Directory -Force | Out-Null
    }
}
```
- `Substring(début, longueur)` : extrait une partie de chaîne.
- `switch` : associe une couleur au service (insensible à la casse par défaut).
- `Join-Path` : construit un chemin proprement, sans se planter sur les `\`.
- `Test-Path` : vérifie si le dossier existe déjà.
- `New-Item -Force` : crée le dossier ET le dossier parent (agence) s'il manque.

---

## 4. Préparer un Server Core (TP4)

### Configuration IP, DNS et nom

```powershell
$Index = (Get-NetAdapter | Where-Object Status -eq "Up" | Select-Object -First 1).ifIndex
```
Récupère l'index de la carte réseau active (évite le plantage s'il y a plusieurs cartes).

```powershell
New-NetIPAddress -InterfaceIndex $Index -IPAddress <ip_serveur> -PrefixLength <cidr> -DefaultGateway <ip_passerelle>
```
Attribue l'IP fixe, le masque (notation CIDR, ex : 24) et la passerelle.

```powershell
Set-DnsClientServerAddress -InterfaceIndex $Index -ServerAddresses ("<dns_primaire>","<dns_secondaire>")
```
Définit les serveurs DNS. Pour un futur DC : DNS primaire = `127.0.0.1`.

```powershell
Rename-Computer -NewName <nom_serveur> -Force
Restart-Computer
```
Renomme la machine puis redémarre pour appliquer.

### Accès SSH

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Set-Service -Name sshd -StartupType Automatic
Start-Service sshd
```
Installe le serveur OpenSSH, le passe en démarrage automatique et le lance.

```powershell
New-Item -Path "C:\scripts" -ItemType Directory
```
Crée le dossier qui recevra les scripts.

```bash
ssh <utilisateur>@<ip_serveur>
scp .\<script>.ps1 <utilisateur>@<ip_serveur>:/scripts/
```
Depuis le poste hôte : connexion SSH puis envoi d'un script dans `C:\scripts`. Si on tombe sur `cmd.exe`, taper `powershell`.

---

## 5. Installer AD DS et promouvoir le DC (TP4)

```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```
Installe le rôle AD DS et ses outils d'administration.

```powershell
$ForestConfiguration = @{
    DomainName                    = "<domaine.local>"
    DomainNetbiosName             = "<NETBIOS>"
    DomainMode                    = "Default"
    ForestMode                    = "Default"
    InstallDns                    = $true
    CreateDnsDelegation           = $false
    DatabasePath                  = "C:\Windows\NTDS"
    LogPath                       = "C:\Windows\NTDS"
    SysvolPath                    = "C:\Windows\SYSVOL"
    SafeModeAdministratorPassword = (Read-Host -AsSecureString "Mot de passe DSRM")
    NoRebootOnCompletion          = $false
    Force                         = $true
}
Install-ADDSForest @ForestConfiguration
```
- `@{ }` + `@ForestConfiguration` : *splatting*, on passe tous les paramètres d'un coup. Les clés s'écrivent **sans tiret**.
- `InstallDns` : installe le DNS intégré à l'AD.
- `SafeModeAdministratorPassword` : mot de passe du mode restauration (DSRM), obligatoire.
- Le serveur redémarre tout seul à la fin.

```powershell
Get-WindowsFeature | Where-Object Installed
```
Liste les rôles et fonctionnalités installés (vérif AD DS, DNS, DHCP).

---

## 6. Installer et configurer DHCP (TP4)

```powershell
$NomServeur    = "<nom_serveur.domaine.local>"
$IPServeur     = "<ip_serveur>"
$AdresseReseau = "<adresse_reseau>"
$Masque        = "<masque>"
$NomEtendue    = "<nom_etendue>"
$IPDebut       = "<ip_debut>"
$IPFin         = "<ip_fin>"
$IPPasserelle  = "<ip_passerelle>"
$DNS           = "<dns_primaire>","<dns_secondaire>"
$DureeBail     = New-TimeSpan -Hours <nb_heures>

# Installation et autorisation
Install-WindowsFeature -Name DHCP -IncludeManagementTools
Add-DhcpServerSecurityGroup
Restart-Service dhcpserver
Add-DhcpServerInDC -DnsName $NomServeur -IPAddress $IPServeur
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\ServerManager\Roles\12" -Name ConfigurationState -Value 2

# Suppression de l'étendue si elle existe déjà
if (Get-DhcpServerv4Scope -ScopeId $AdresseReseau -ErrorAction SilentlyContinue) {
    Remove-DhcpServerv4Scope -ScopeId $AdresseReseau -Force
}

# Création de l'étendue et des options
Add-DhcpServerv4Scope -Name $NomEtendue -StartRange $IPDebut -EndRange $IPFin `
    -SubnetMask $Masque -LeaseDuration $DureeBail -State Active
Set-DhcpServerv4OptionValue -ScopeId $AdresseReseau -Router $IPPasserelle -DnsServer $DNS -Force
```
- `Add-DhcpServerSecurityGroup` : crée les groupes locaux *Administrateurs DHCP* / *Utilisateurs DHCP*.
- `Add-DhcpServerInDC` : autorise le serveur DHCP dans l'AD (sinon il ne distribue rien).
- `Set-ItemProperty ...Roles\12` : supprime l'alerte « configuration post-déploiement » du gestionnaire de serveur.
- `-ErrorAction SilentlyContinue` sur le `Get` : sans ça, le test plante quand l'étendue n'existe pas.
- `Remove-DhcpServerv4Scope` : ⚠️ supprime l'étendue **avec ses baux et réservations**.
- `-LeaseDuration` : durée du bail (remplace l'option 51).
- `-Router` = option 3 (passerelle), `-DnsServer` = option 6. `-Force` évite l'échec si un DNS ne répond pas encore.

```powershell
Get-DhcpServerv4Scope -ScopeId <adresse_reseau>
Get-DhcpServerv4OptionValue -ScopeId <adresse_reseau>
```
Vérifie les paramètres et les options de l'étendue.

---

## 7. Administration à distance (TP4)

### Compte d'administration

```powershell
New-ADUser -Name "<nom>" -SamAccountName "<login>" -UserPrincipalName "<login>@<domaine.local>" `
    -Path "CN=Users,<dc=domaine,dc=local>" `
    -AccountPassword (Read-Host -AsSecureString "Mot de passe") `
    -Enabled $true -Description "<description>"
```
Crée un compte dans le conteneur `Users`. `Read-Host -AsSecureString` évite de laisser le mot de passe en clair dans le script.

```powershell
Add-ADGroupMember -Identity "<groupe_admin>" -Members "<login>"
```
Ajoute le compte au groupe d'admins (`Administrateurs` sur un serveur FR, `Admins du domaine` pour des droits domaine complets).

### RSAT sur le poste admin

```powershell
Add-WindowsCapability -Online -Name Rsat.ServerManager.Tools~~~~0.0.1.0
Add-WindowsCapability -Online -Name Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0
Add-WindowsCapability -Online -Name Rsat.Dns.Tools~~~~0.0.1.0
Add-WindowsCapability -Online -Name Rsat.GroupPolicy.Management.Tools~~~~0.0.1.0
Add-WindowsCapability -Online -Name Rsat.DHCP.Tools~~~~0.0.1.0
```
Installe gestionnaire de serveur, outils AD, DNS, GPO et DHCP sur le client Windows.

### Hôtes de confiance WinRM (poste hors domaine)

```powershell
Set-Item WSMan:\localhost\Client\TrustedHosts -Value "<nom_ou_ip_machine_distante>"
```
Autorise la gestion à distance avec une machine hors domaine. À faire des deux côtés (chacun déclare l'autre).

---

## 8. Commandes Active Directory de base (TP5)

```powershell
Add-WindowsFeature RSAT-AD-PowerShell
Import-Module ActiveDirectory
```
Installe puis charge le module PowerShell AD.

```powershell
New-ADOrganizationalUnit -Name "<nom_UO>" -Path "<dc=domaine,dc=local>"
```
Crée une unité d'organisation.

```powershell
New-ADUser -Name "<Prénom Nom>" -GivenName <prénom> -Surname <nom> `
    -SamAccountName <login> -UserPrincipalName <login>@<domaine.local> `
    -Path "ou=<nom_UO>,<dc=domaine,dc=local>" `
    -AccountPassword (Read-Host -AsSecureString "Mot de passe") -Enabled $true
```
Crée un utilisateur actif dans une UO.

```powershell
New-ADGroup -Name "<nom_groupe>" -GroupScope Global -GroupCategory Security -Path "ou=<nom_UO>,<dc=domaine,dc=local>"
```
Crée un groupe de sécurité global.

```powershell
Add-ADGroupMember -Identity "<nom_groupe>" -Members "<login>"
```
Ajoute un utilisateur à un groupe.

```powershell
Enable-ADAccount  -Identity <login>
Disable-ADAccount -Identity <login>
Unlock-ADAccount  -Identity <login>
```
Active, désactive ou déverrouille un compte.

```powershell
Get-ADGroupMember "<nom_groupe>" | Disable-ADAccount
```
Désactive tous les membres d'un groupe.

```powershell
Get-ADUser -Filter * | Format-List
```
Liste tous les comptes de l'annuaire.

```powershell
Remove-ADUser -Identity <login>
```
Supprime un compte (demande confirmation).

```powershell
Get-Command *-AD*
```
Liste toutes les cmdlets du module AD.

---

## 9. Import CSV vers l'AD (TP5)

```powershell
Import-Module ActiveDirectory

$DN       = "<dc=domaine,dc=local>"
$Domaine  = "<domaine.local>"
$UORacine = "<nom_UO_racine>"
$CSV      = "<chemin\fichier.csv>"
$Export   = "<chemin\mots_de_passe.csv>"
$OURacine = "ou=$UORacine,$DN"

# Correspondance service CSV -> UO / groupe
$Services = @{
    "ACCUEIL"      = @{ UO = "Accueil";      Groupe = "Accueil" }
    "COMPTABLE"    = @{ UO = "Comptabilité"; Groupe = "Comptables" }
    "INFORMATIQUE" = @{ UO = "Informatique"; Groupe = "Informaticiens" }
}

function New-MotDePasse {
    param([int]$Longueur = 12)
    $maj = "ABCDEFGHJKLMNPQRSTUVWXYZ"
    $min = "abcdefghijkmnpqrstuvwxyz"
    $chi = "23456789"
    $spe = "!@#%*-_+?"
    $tous = $maj + $min + $chi + $spe
    $car = @(
        $maj[(Get-Random -Maximum $maj.Length)]
        $min[(Get-Random -Maximum $min.Length)]
        $chi[(Get-Random -Maximum $chi.Length)]
        $spe[(Get-Random -Maximum $spe.Length)]
    )
    $car += 1..($Longueur - 4) | ForEach-Object { $tous[(Get-Random -Maximum $tous.Length)] }
    -join ($car | Sort-Object { Get-Random })
}

function Remove-Accents {
    param([string]$Texte)
    $norm = $Texte.Normalize([Text.NormalizationForm]::FormD)
    -join ($norm.ToCharArray() | Where-Object {
        [Globalization.CharUnicodeInfo]::GetUnicodeCategory($_) -ne "NonSpacingMark"
    })
}

function New-UOSiAbsente {
    param($Nom, $Chemin)
    if (-not (Get-ADOrganizationalUnit -Filter "DistinguishedName -eq 'ou=$Nom,$Chemin'")) {
        New-ADOrganizationalUnit -Name $Nom -Path $Chemin -ProtectedFromAccidentalDeletion $false
    } else { Write-Output "UO $Nom déjà présente" }
}

function New-GroupeSiAbsent {
    param($Nom, $Chemin)
    if (-not (Get-ADGroup -Filter "Name -eq '$Nom'")) {
        New-ADGroup -Name $Nom -Path $Chemin -GroupScope Global -GroupCategory Security
    } else { Write-Output "Groupe $Nom déjà présent" }
}

# Arborescence
New-UOSiAbsente -Nom $UORacine -Chemin $DN
foreach ($s in $Services.Values) {
    New-UOSiAbsente    -Nom $s.UO     -Chemin $OURacine
    New-GroupeSiAbsent -Nom $s.Groupe -Chemin "ou=$($s.UO),$OURacine"
}

# Utilisateurs
$Resultats = foreach ($user in Import-Csv -Path $CSV -Delimiter ";" -Encoding UTF8) {
    $prenom  = $user.firstname
    $nom     = $user.lastname
    $login   = (Remove-Accents ($prenom.Substring(0,1) + $nom)).ToLower() -replace '[^a-z0-9]', ''
    $service = $Services[$user.Function]
    $OU      = if ($service) { "ou=$($service.UO),$OURacine" } else { $OURacine }

    if (Get-ADUser -Filter "SamAccountName -eq '$login'") {
        Write-Warning "$login existe déjà"
        continue
    }

    $mdp = New-MotDePasse
    New-ADUser -Name "$prenom $nom" -GivenName $prenom -Surname $nom `
        -SamAccountName $login -UserPrincipalName "$login@$Domaine" `
        -EmailAddress $user.email `
        -AccountPassword (ConvertTo-SecureString $mdp -AsPlainText -Force) `
        -ChangePasswordAtLogon $true -Enabled $true -Path $OU

    if ($service) { Add-ADGroupMember -Identity $service.Groupe -Members $login }

    [PSCustomObject]@{ Login = $login; MotDePasse = $mdp }
}

$Resultats | Export-Csv -Path $Export -Delimiter ";" -NoTypeInformation -Encoding UTF8
```
- `$Services` : table de correspondance service → UO/groupe, plus propre qu'un gros `switch`.
- `New-MotDePasse` : génère un mot de passe aléatoire d'au moins 1 majuscule, 1 minuscule, 1 chiffre, 1 spécial, puis mélange le tout.
- `Remove-Accents` + `-replace '[^a-z0-9]'` : login sans accent ni espace (ex : `Émilie LE GALL` → `elegall`). Le `SamAccountName` est limité à 20 caractères.
- `Get-ADUser -Filter` : évite l'erreur si le compte existe déjà.
- `-ChangePasswordAtLogon $true` : l'utilisateur doit changer son mot de passe à la première connexion.
- `Export-Csv` : sauvegarde login + mot de passe pour les transmettre aux utilisateurs.

> ⚠️ Le fichier exporté contient les mots de passe **en clair** : à distribuer puis supprimer.
>
> 💡 Corrections par rapport au script d'origine : `$user.email` (et pas `$user.$email`), et l'ajout au groupe ne se fait que si un service correspond (sinon le groupe de la ligne précédente était réutilisé).

---

## 10. Dossiers personnels et droits NTFS (TP5)

### Prérequis

```powershell
Install-Module -Name NTFSSecurity
```
Installe le module depuis la PowerShell Gallery. Hors ligne : copier le dossier `NTFSSecurity` dans `C:\Users\<utilisateur>\Documents\WindowsPowerShell\Modules\`.

```powershell
Import-Module NTFSSecurity
```
Charge le module (cmdlets `Add-NTFSAccess`, `Set-NTFSOwner`, etc.).

```powershell
New-Item -Path "<C:\data>" -ItemType Directory
New-SmbShare -Name "<nom_partage>" -Path "<C:\data>" -FullAccess "<groupe_utilisateurs_du_domaine>"
```
Crée le dossier racine et le partage SMB. Les droits de partage restent larges, c'est le NTFS qui restreint chaque dossier.

### Bloc à ajouter dans la boucle du script d'import (après `New-ADUser`)

```powershell
$data    = "<C:\data>"
$partage = "\\<nom_ou_ip_serveur>\<nom_partage>"

$dossier = Join-Path $data $login
if (-not (Test-Path $dossier)) {
    New-Item -Path $dossier -ItemType Directory | Out-Null
    Add-NTFSAccess -Path $dossier -Account "<NETBIOS>\$login" -AccessRights FullControl
    Add-NTFSAccess -Path $dossier -Account "S-1-5-32-544" -AccessRights FullControl
    Disable-NTFSAccessInheritance -Path $dossier -RemoveInheritedAccessRules
    Set-NTFSOwner  -Path $dossier -Account "<NETBIOS>\$login"
} else { Write-Output "Le dossier $login existe déjà" }

Set-ADUser -Identity $login -HomeDrive "<lettre>:" -HomeDirectory "$partage\$login"
```
- `Add-NTFSAccess` : donne le contrôle total à l'utilisateur, puis aux administrateurs (`S-1-5-32-544` = SID universel du groupe Administrateurs, marche quelle que soit la langue).
- `Disable-NTFSAccessInheritance -RemoveInheritedAccessRules` : coupe l'héritage pour que les autres utilisateurs ne voient pas le dossier.
- `Set-NTFSOwner` : rend l'utilisateur propriétaire de son dossier.
- `Set-ADUser -HomeDrive -HomeDirectory` : monte automatiquement le lecteur perso à l'ouverture de session.

---

## 11. Nettoyage de l'environnement (TP5)

> ⚠️ Actions **irréversibles** : supprime tous les comptes, groupes et fichiers créés. Tester d'abord avec `-WhatIf`.

```powershell
Remove-ADOrganizationalUnit -Identity "ou=<nom_UO_racine>,<dc=domaine,dc=local>" -Recursive -WhatIf
```
Simule la suppression pour voir ce qui serait effacé.

```powershell
Remove-ADOrganizationalUnit -Identity "ou=<nom_UO_racine>,<dc=domaine,dc=local>" -Recursive -Confirm:$false
```
Supprime l'UO et **tout son contenu** (sous-UO, utilisateurs, groupes). Ne marche que si l'UO n'est pas protégée contre la suppression.

```powershell
Set-ADOrganizationalUnit -Identity "ou=<nom_UO_racine>,<dc=domaine,dc=local>" -ProtectedFromAccidentalDeletion $false
```
Retire la protection si l'UO a été créée sans `-ProtectedFromAccidentalDeletion $false`.

```powershell
Remove-Item -Path "<C:\data>\*" -Recurse -Force
```
Vide le dossier des données utilisateurs sans supprimer le dossier racine ni le partage.

---

## 12. Récapitulatif des cmdlets

### Scripting et manipulation de données

| Cmdlet | Alias | Rôle | Section |
|---|---|---|---|
| `Get-ExecutionPolicy` | | Affiche la politique d'exécution des scripts | 1 |
| `Set-ExecutionPolicy` | | Modifie la politique d'exécution des scripts | 1 |
| `Get-Command` | `gcm` | Liste les cmdlets disponibles | 8 |
| `Get-ChildItem` | `ls`, `dir`, `gci` | Liste le contenu d'un dossier | 2 |
| `Where-Object` | `where`, `?` | Filtre les objets du pipe | 2, 3 |
| `ForEach-Object` | `foreach`, `%` | Exécute un bloc sur chaque objet du pipe | 2, 3 |
| `Measure-Object` | `measure` | Calcule somme, moyenne, nombre d'objets | 2 |
| `Select-Object` | `select` | Sélectionne des objets ou des propriétés | 4 |
| `Sort-Object` | `sort` | Trie les objets | 9 |
| `Format-Table` | `ft` | Affiche le résultat en tableau | 3 |
| `Format-List` | `fl` | Affiche le résultat en liste | 8 |
| `Write-Host` | | Affiche du texte à l'écran (avec couleur possible) | 2, 3 |
| `Write-Output` | `echo` | Envoie un objet dans le pipe ou à l'écran | 2, 9 |
| `Write-Warning` | | Affiche un message d'avertissement | 9 |
| `Read-Host` | | Demande une saisie à l'utilisateur | 2, 5, 7 |
| `Import-Csv` | `ipcsv` | Lit un fichier CSV en objets | 3, 9 |
| `Export-Csv` | `epcsv` | Écrit des objets dans un fichier CSV | 9 |
| `Get-Random` | | Génère un nombre ou une sélection aléatoire | 9 |
| `New-TimeSpan` | | Crée une durée (heures, jours…) | 6 |
| `ConvertTo-SecureString` | | Convertit un texte en chaîne sécurisée | 9 |
| `Out-Null` | | Supprime l'affichage d'un résultat | 3, 10 |

### Fichiers et registre

| Cmdlet | Alias | Rôle | Section |
|---|---|---|---|
| `Test-Path` | | Vérifie si un chemin existe | 3, 10 |
| `New-Item` | `ni`, `md` | Crée un fichier ou un dossier | 3, 4, 10 |
| `Remove-Item` | `rm`, `del` | Supprime un fichier ou un dossier | 11 |
| `Join-Path` | | Construit un chemin proprement | 3, 10 |
| `Set-Item` | `si` | Modifie la valeur d'un élément (ex : WSMan) | 7 |
| `Set-ItemProperty` | `sp` | Modifie une propriété (ex : clé de registre) | 6 |

### Système, réseau et rôles

| Cmdlet | Alias | Rôle | Section |
|---|---|---|---|
| `Get-NetAdapter` | | Liste les cartes réseau | 4 |
| `New-NetIPAddress` | | Attribue une IP fixe et une passerelle | 4 |
| `Set-DnsClientServerAddress` | | Définit les serveurs DNS d'une carte | 4 |
| `Rename-Computer` | | Renomme la machine | 4 |
| `Restart-Computer` | | Redémarre la machine | 4 |
| `Add-WindowsCapability` | | Installe une capacité (OpenSSH, RSAT) | 4, 7 |
| `Install-WindowsFeature` | `Add-WindowsFeature` | Installe un rôle ou une fonctionnalité serveur | 5, 6, 8 |
| `Get-WindowsFeature` | | Liste les rôles et fonctionnalités | 5 |
| `Set-Service` | | Modifie un service (type de démarrage) | 4 |
| `Start-Service` | | Démarre un service | 4 |
| `Restart-Service` | | Redémarre un service | 6 |
| `New-SmbShare` | | Crée un partage réseau SMB | 10 |
| `Install-Module` | | Installe un module depuis la PowerShell Gallery | 10 |
| `Import-Module` | `ipmo` | Charge un module dans la session | 8, 9, 10 |

### Active Directory

| Cmdlet | Rôle | Section |
|---|---|---|
| `Install-ADDSForest` | Crée une nouvelle forêt et promeut le serveur en DC | 5 |
| `New-ADOrganizationalUnit` | Crée une UO | 8, 9 |
| `Get-ADOrganizationalUnit` | Recherche une ou plusieurs UO | 9 |
| `Set-ADOrganizationalUnit` | Modifie une UO (ex : protection contre la suppression) | 11 |
| `Remove-ADOrganizationalUnit` | Supprime une UO (et son contenu avec `-Recursive`) | 11 |
| `New-ADUser` | Crée un utilisateur | 7, 8, 9 |
| `Get-ADUser` | Recherche un ou plusieurs utilisateurs | 8, 9 |
| `Set-ADUser` | Modifie un utilisateur (ex : lecteur perso) | 10 |
| `Remove-ADUser` | Supprime un utilisateur | 8 |
| `New-ADGroup` | Crée un groupe | 8, 9 |
| `Get-ADGroup` | Recherche un ou plusieurs groupes | 9 |
| `Add-ADGroupMember` | Ajoute des membres à un groupe | 7, 8, 9 |
| `Get-ADGroupMember` | Liste les membres d'un groupe | 8 |
| `Enable-ADAccount` | Active un compte | 8 |
| `Disable-ADAccount` | Désactive un compte | 8 |
| `Unlock-ADAccount` | Déverrouille un compte | 8 |

### DHCP

| Cmdlet | Rôle | Section |
|---|---|---|
| `Add-DhcpServerSecurityGroup` | Crée les groupes locaux d'administration DHCP | 6 |
| `Add-DhcpServerInDC` | Autorise le serveur DHCP dans l'AD | 6 |
| `Add-DhcpServerv4Scope` | Crée une étendue IPv4 | 6 |
| `Get-DhcpServerv4Scope` | Affiche une ou plusieurs étendues | 6 |
| `Remove-DhcpServerv4Scope` | Supprime une étendue | 6 |
| `Set-DhcpServerv4OptionValue` | Définit les options (passerelle, DNS…) | 6 |
| `Get-DhcpServerv4OptionValue` | Affiche les options d'une étendue | 6 |

### NTFSSecurity

| Cmdlet | Rôle | Section |
|---|---|---|
| `Add-NTFSAccess` | Ajoute une permission NTFS sur un dossier | 10 |
| `Disable-NTFSAccessInheritance` | Coupe l'héritage des permissions | 10 |
| `Set-NTFSOwner` | Change le propriétaire d'un dossier | 10 |
