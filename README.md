# 🛡️ Lab 14 — Bypass Root Detection Android : Frida, Objection & Hooks Natifs

> **Cours** : Sécurité des applications mobiles  
> **Étudiant** : Zakaria Aouinati  
> **École** : ENSA Marrakech  
> **Date** : Juin 2025  
> **Type** : Audit défensif — environnement contrôlé et autorisé  

> ⚠️ **Avertissement légal** : Utilisez ces techniques uniquement sur des appareils/applications que vous possédez ou pour lesquels vous avez une autorisation écrite (audit, recherche, cours). Rooter/patcher un appareil peut annuler la garantie, effacer des données, dégrader certains services (ex. Widevine), et exposer l'appareil à des risques.

---

## 📋 Table des matières

1. [Objectifs](#-objectifs)
2. [Étape 1 — Préparer l'environnement](#-étape-1--préparer-lenvironnement-débutant)
3. [Étape 2 — Démarrer frida-server sur l'appareil](#-étape-2--démarrer-frida-server-sur-lappareil)
4. [Étape 3 — Comprendre Frida en 10 minutes](#-étape-3--frida-comprendre-en-10-minutes)
5. [Étape 4 — Bypass Java avec Frida](#-étape-4--bypass-de-la-détection-de-root-avec-frida)
6. [Étape 4.1 — Hooks natifs C/C++](#-étape-41--bypass-des-checks-natifs-cc)
7. [Étape 5 — Bypass avec Objection](#-étape-5--bypass-avec-objection-plus-simple)
8. [Étape 6 — Medusa](#-étape-6--medusa-si-utilisé)
9. [Étape 7 — Magisk (masquage système)](#-étape-7--quand-préférer-magisk-masquage-système)
10. [Étape 8 — Dépannage complet](#-étape-8--dépannage-complet)
11. [Étape 9 — Checklist rapide](#-étape-9--checklist-rapide)
12. [Exercices guidés](#-exercices-guidés)

---

## 🎯 Objectifs

- Maîtriser l'environnement complet **Frida + ADB + frida-server** de A à Z
- Bypasser la détection de root côté **Java** avec des hooks ciblés
- Bypasser la détection côté **natif C/C++** via hooks libc (`open`, `access`, `stat`, etc.)
- Utiliser **Objection** comme raccourci haut niveau au-dessus de Frida
- Connaître les limites et savoir quand utiliser **Magisk** à la place

---

## ⚙️ Étape 1 — Préparer l'environnement (débutant)

### 1.1 Installer Python et les outils Frida côté PC

```bash
# Vérifier Python et pip
python --version
pip --version

# Installer Frida client + CLI
pip install --upgrade frida frida-tools

# Vérifier Frida
frida --version
python -c "import frida; print(frida.__version__)"
```

> 💡 **Conseil Windows (PowerShell)** : Si `frida` n'est pas reconnu, ajoutez le dossier Scripts de Python au PATH :  
> `%USERPROFILE%\AppData\Roaming\Python\Python311\Scripts`  
> Ou utilisez : `python -m pip install --upgrade frida frida-tools`

### 1.2 Installer ADB (Android Platform Tools)

- Télécharger depuis : [https://developer.android.com/tools/releases/platform-tools](https://developer.android.com/tools/releases/platform-tools)
- Ouvrir un terminal dans le dossier `platform-tools` (ou ajouter au PATH)

```bash
adb version
adb devices
# Résultat attendu : appareil listé avec l'état "device" (pas "unauthorized")
```

### Activer le Débogage USB sur l'appareil

```
Paramètres → À propos du téléphone → taper 7× sur "Numéro de build"
→ Paramètres → Système → Options développeur → activer "Débogage USB"
→ Rebrancher le câble → accepter "Autoriser le débogage USB"
```

> 💡 **Drivers Windows** : Si l'appareil n'apparaît pas, installez le driver OEM (Samsung/Google/OnePlus/Xiaomi) ou le Google USB Driver via l'Android SDK Manager. Essayez aussi un autre port USB ou basculez le mode USB en "Fichier" / "PTP".

### ✅ Checklist étape 1

- [x] `python --version` et `pip --version` retournent des valeurs
- [x] `frida --version` retourne un numéro de version
- [x] `adb devices` liste l'appareil avec l'état `device`

---

## 📡 Étape 2 — Démarrer frida-server sur l'appareil

### 2.1 Trouver l'architecture CPU

```bash
adb shell getprop ro.product.cpu.abi
# Exemples : arm64-v8a (téléphones récents) | armeabi-v7a | x86_64 (émulateurs)
```

### 2.2 Télécharger la bonne version de frida-server

Depuis [https://github.com/frida/frida/releases](https://github.com/frida/frida/releases) :  
Télécharger `frida-server-<même_version_que_frida_PC>-android-<arch>.xz`

```bash
# Décompresser (macOS/Linux)
tar xf frida-server-*.xz

# Windows : utiliser 7-Zip → clic droit → Extraire ici
```

> ⚠️ La version de `frida-server` doit correspondre **exactement** à `frida --version` côté PC.

### 2.3 Pousser et lancer frida-server

```bash
adb push frida-server /data/local/tmp/
adb shell chmod 755 /data/local/tmp/frida-server

# Lancer (laisser ce terminal ouvert)
adb shell "/data/local/tmp/frida-server -l 0.0.0.0"

# Ou en arrière-plan
adb shell "nohup /data/local/tmp/frida-server -l 0.0.0.0 >/dev/null 2>&1 &"
```

### 2.4 Port forwarding (si nécessaire)

```bash
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043
```

### 2.5 Valider côté PC

```bash
frida-ps -Uai
# La liste des apps/processus de l'appareil doit s'afficher
```

### ✅ Checklist étape 2

- [x] Architecture CPU identifiée
- [x] `frida-server` de la même version que le client PC téléchargé et poussé
- [x] `frida-server` lancé sur l'appareil
- [x] `frida-ps -Uai` liste les applications

---

## 🧠 Étape 3 — Frida : comprendre en 10 minutes

### Mots-clés essentiels

| Option | Signification |
|---|---|
| `-U` | Cible un appareil USB |
| `-f <package>` | **Spawn** : démarre l'app et injecte au tout début |
| `-n <ProcessName>` | **Attach** : s'attache à un processus déjà lancé |
| `Java.perform(...)` | Attend que la VM Java soit prête pour installer les hooks |
| `--no-pause` | Ne pas mettre en pause après injection |

### Test minimal — `hello.js`

Créez `hello.js` sur votre PC :

```javascript
Java.perform(function () {
  console.log("[+] Script injecté : Java.perform OK");
});
```

Lancer sur l'app cible :

```bash
frida -U -f <package> -l hello.js --no-pause
```

**Résultat attendu** : l'app démarre et vous voyez `[+] Script injecté : Java.perform OK`

> 💡 **Astuce timing** : Si l'app crashe avec `-f` (spawn), essayez `-n` (ouvrir l'app d'abord, puis attacher) :
> ```bash
> frida -U -n "NomDuProcessus" -l hello.js
> ```

---

## 🔓 Étape 4 — Bypass de la détection de root avec Frida

### Techniques de détection Java courantes

| Technique | Méthode |
|---|---|
| Lecture de `Build.TAGS` | Cherche `test-keys` |
| Recherche de fichiers | `java.io.File.exists()` sur `/system/xbin/su`, `busybox`, etc. |
| Exécution de commandes | `Runtime.getRuntime().exec("su")`, `which su` |
| Librairies tierces | `RootBeer.isRooted()` |

### Script `bypass_root_basic.js`

```javascript
// bypass_root_basic.js — Neutralise les checks Java basiques de détection root

const suspiciousPaths = [
  "/system/bin/su", "/system/xbin/su", "/sbin/su", "/system/su",
  "/system/app/Superuser.apk", "/system/app/SuperSU.apk",
  "/system/bin/busybox", "/system/xbin/busybox"
];

function lc(s) {
  try { return ("" + s).toLowerCase(); } catch (_) { return ""; }
}

Java.perform(function () {

  // 1) Build.TAGS → retour propre
  try {
    const Build = Java.use('android.os.Build');
    Object.defineProperty(Build, 'TAGS', {
      get: function () { return 'release-keys'; }
    });
    console.log('[+] Build.TAGS -> release-keys');
  } catch (e) { console.log('[-] Build.TAGS hook failed:', e); }

  // 2) RootBeer (si présent dans l'application)
  try {
    const RB = Java.use('com.scottyab.rootbeer.RootBeer');
    RB.isRooted.implementation = function () {
      console.log('[+] RootBeer.isRooted -> false');
      return false;
    };
    if (RB.isRootedWithBusyBoxCheck) {
      RB.isRootedWithBusyBoxCheck.implementation = function () {
        console.log('[+] RootBeer.isRootedWithBusyBoxCheck -> false');
        return false;
      };
    }
  } catch (e) { console.log('[*] RootBeer non présent'); }

  // 3) File.exists() → retourner false pour chemins suspects
  try {
    const File = Java.use('java.io.File');
    File.exists.implementation = function () {
      const p = this.getAbsolutePath();
      if (suspiciousPaths.indexOf(p) !== -1) {
        console.log('[+] File.exists bypass:', p);
        return false;
      }
      return this.exists.call(this);
    };
  } catch (e) { console.log('[-] File.exists hook failed:', e); }

  // 4) Runtime.exec() → bloquer su/which/busybox
  try {
    const Runtime = Java.use('java.lang.Runtime');
    const JString = Java.use('java.lang.String');
    const StringArray = Java.use('[Ljava.lang.String;');

    function suspicious(cmd) {
      const s = lc(Array.isArray(cmd) ? cmd.join(' ') : cmd);
      return s.startsWith('su') || s.includes(' which su') ||
             s.includes(' busybox') || s.includes(' su ');
    }

    Runtime.exec.overload('java.lang.String').implementation = function (cmd) {
      if (suspicious(cmd)) {
        console.log('[+] Blocked Runtime.exec:', cmd);
        return this.exec(JString.$new('echo'));
      }
      return this.exec(cmd);
    };

    Runtime.exec.overload('[Ljava.lang.String;').implementation = function (arr) {
      const js = arr ? Array.from(arr) : [];
      if (suspicious(js)) {
        console.log('[+] Blocked Runtime.exec:', js.join(' '));
        const repl = StringArray.$new(1);
        repl[0] = JString.$new('echo');
        return this.exec(repl);
      }
      return this.exec(arr);
    };

    Runtime.exec.overload('java.lang.String', '[Ljava.lang.String;').implementation = function (cmd, env) {
      if (suspicious(cmd)) {
        console.log('[+] Blocked Runtime.exec:', cmd);
        return this.exec(JString.$new('echo'), env);
      }
      return this.exec(cmd, env);
    };

    Runtime.exec.overload('[Ljava.lang.String;', '[Ljava.lang.String;').implementation = function (arr, env) {
      const js = arr ? Array.from(arr) : [];
      if (suspicious(js)) {
        console.log('[+] Blocked Runtime.exec:', js.join(' '));
        const repl = StringArray.$new(1);
        repl[0] = JString.$new('echo');
        return this.exec(repl, env);
      }
      return this.exec(arr, env);
    };

    console.log('[+] Runtime.exec hooks installés');
  } catch (e) { console.log('[-] Runtime.exec hooks failed:', e); }

  console.log('[+] Bypass Java installé');
});
```

### Exécution

```bash
frida -U -f <package> -l bypass_root_basic.js --no-pause
```

**Résultat attendu** : l'app ne détecte plus le root pour les checks Java. Observez les logs `[+]`.

### ✅ Checklist étape 4

- [x] `bypass_root_basic.js` créé sur le PC
- [x] Script lancé avec `frida -U -f <package> -l bypass_root_basic.js --no-pause`
- [x] Messages `[+]` visibles dans la console
- [x] L'application n'affiche plus d'alerte root

---

## ⚙️ Étape 4.1 — Bypass des checks natifs (C/C++)

Certaines apps cherchent `su` en natif via les syscalls `open`, `openat`, `access`, `stat`. Il faut bloquer ces appels directement au niveau de la libc.

### Script `bypass_native.js`

```javascript
// bypass_native.js — Bloque les appels libc vers des chemins suspects

const SUS = [
  '/system/bin/su', '/system/xbin/su', '/sbin/su', '/system/su',
  '/system/bin/busybox', '/system/xbin/busybox'
];

function isSus(ptrPath) {
  try {
    const p = ptrPath.readCString();
    return !!p && (
      SUS.indexOf(p) !== -1 ||
      p.includes('/proc/mounts') ||
      p.includes('/proc/self/mounts')
    );
  } catch (_) { return false; }
}

function hookLibc(name, pathArgIndex) {
  const addr = Module.findExportByName('libc.so', name) ||
               Module.findExportByName(null, name);
  if (!addr) return console.log('[*] Export introuvable:', name);

  Interceptor.attach(addr, {
    onEnter(args) {
      const pArg = pathArgIndex >= 0 ? args[pathArgIndex] : null;
      if (pArg && isSus(pArg)) {
        this.block = true;
        this.path = pArg.readCString();
      }
    },
    onLeave(retval) {
      if (this.block) {
        console.log('[+] Blocked', name, 'on', this.path);
        retval.replace(ptr(-1));
      }
    }
  });
  console.log('[+] Hooked', name);
}

hookLibc('open',   0);   // int open(const char *pathname, int flags, ...)
hookLibc('openat', 1);   // int openat(int dirfd, const char *pathname, ...)
hookLibc('access', 0);   // int access(const char *pathname, int mode)
hookLibc('stat',   0);   // int stat(const char *pathname, struct stat *buf)
hookLibc('lstat',  0);   // int lstat(const char *pathname, struct stat *buf)
```

### Exécution combinée Java + Natif

```bash
frida -U -f <package> -l bypass_root_basic.js -l bypass_native.js --no-pause
```

### Découvrir les chemins consultés avec frida-trace

```bash
frida-trace -U -i open -i access -i stat -i openat -i fopen -i readlink <package>
```

> Ajoutez les chemins découverts à la liste `SUS` dans `bypass_native.js` pour les bloquer.

### ✅ Checklist étape 4.1

- [x] `bypass_native.js` créé sur le PC
- [x] Lancement combiné avec `bypass_root_basic.js`
- [x] Logs `[+] Blocked open on /system/xbin/su` visibles
- [x] Détection native neutralisée

---

## 🔧 Étape 5 — Bypass avec Objection (plus simple)

Objection est une surcouche à Frida avec des commandes prêtes à l'emploi, sans avoir à écrire de scripts.

### 5.1 Installer Objection

```bash
# Méthode recommandée (isolation via pipx)
pip install --user pipx
pipx ensurepath
pipx install objection

# Ou directement via pip
pip install --upgrade objection

# Vérifier
objection --version
```

### 5.2 Lancer avec Objection

Assurez-vous que `frida-server` est démarré (Étape 2), puis :

```bash
# Spawn : démarrer l'app et désactiver le root detection au lancement
objection -g <package> explore --startup-command "android root disable"

# Attach : s'attacher à une app déjà ouverte
objection -g <package> explore
# Puis dans l'invite Objection :
android root disable
```

### Ce que fait `android root disable`

| Action | Détail |
|---|---|
| `Build.TAGS` | Forcé à `release-keys` |
| `File.exists()` | Retourne `false` pour `su`/`busybox` |
| `Runtime.exec()` | Bloque `su`, `which su`, `busybox` |
| RootBeer | Patches automatiques si librairie présente |

### Commandes utiles dans la console Objection

```bash
android root disable
android sslpinning disable
android hooking search classes root
android hooking search methods isRoot
android hooking set return_value com.example.RootCheck isRooted false
android intent launch_activity <ActivityName>
help android hooking
```

> 💡 Si l'app utilise du natif agressif, combinez avec `bypass_native.js` via Frida en parallèle.

---

## 🦾 Étape 6 — Medusa (si utilisé)

```bash
# Installation via git
git clone <URL_Medusa>
cd Medusa
pip install -r requirements.txt

# Aide
python medusa.py --help

# Exécutions typiques (ajustez selon votre version)
python medusa.py --usb --spawn <package> --module root-bypass
# ou
medusa --usb --attach "NomDuProcessus" --module root-bypass
```

> En cas d'échec ou si Medusa est indisponible, repassez en Frida pur (Étape 4).

---

## 🏰 Étape 7 — Quand préférer Magisk (masquage système)

| Approche | Cas d'usage |
|---|---|
| **Frida / Objection / Medusa** | Contournement à l'exécution, in-app, lab ponctuel |
| **Magisk** | Masquage global au niveau système, plusieurs apps simultanément |

### Choisir Magisk si :

- L'app vérifie via **Play Integrity / SafetyNet** ou des propriétés système profondes
- Vous voulez un masquage global sans injecter à chaque démarrage

### Étapes résumées Magisk

```
1. Rooter avec Magisk (boot patché)
2. Activer Zygisk dans les paramètres Magisk
3. Configurer la DenyList (app cible + Play Services + Play Store)
4. Installer modules si besoin : Play Integrity Fix, MagiskHide Props Config, Shamiko
5. Nettoyer données Play Store/Services → redémarrer → tester
```

> ⚠️ **Limite** : `Strong Integrity` (attestation matérielle) est généralement non contournable sans vulnérabilité hardware.

---

## 🔧 Étape 8 — Dépannage complet

### `frida: command not found` ou Objection introuvable

```bash
python -m pip install --upgrade frida frida-tools objection
# Ajouter le dossier Scripts de Python au PATH
```

### `unable to connect to remote frida-server`

```bash
adb devices                      # → doit afficher "device"
adb shell ps | grep frida        # → frida-server doit tourner
frida --version                  # → aligner avec la version du serveur
adb forward tcp:27042 tcp:27042  # → retenter les forwards
adb forward tcp:27043 tcp:27043
```

### L'app crashe dès l'injection

```bash
# Essayer attach au lieu de spawn
frida -U -n "NomDuProcessus" -l bypass_root_basic.js

# Injecter hello.js d'abord, puis ajouter les hooks progressivement
frida -U -f <package> -l hello.js --no-pause
```

### Obfuscation — noms de classes inconnus

```javascript
// Énumérer les classes chargées contenant "root"
Java.perform(function () {
  Java.enumerateLoadedClasses({
    onMatch: function (n) {
      if (n.toLowerCase().includes('root')) console.log(n);
    },
    onComplete: function () { console.log('done'); }
  });
});
```

```bash
# Tracer côté natif
frida-trace -U -i open -i access -i stat -i openat -i fopen -i readlink <package>
```

### L'app détecte Frida

```bash
# Attacher après lancement
frida -U -n "NomDuProcessus" -l bypass_root_basic.js
```

Script `anti_frida.js` minimal :

```javascript
Java.perform(function () {
  try {
    const Sys = Java.use('java.lang.System');
    Sys.getenv.overload('java.lang.String').implementation = function (name) {
      if (name && name.toLowerCase().includes('frida')) {
        console.log('[+] Hide env', name);
        return null;
      }
      return this.getenv(name);
    };
  } catch (e) {}
});
```

> 💡 Sur appareil non rooté, vous pourrez hooker les apps utilisateur mais pas certains processus système.

---

## ✅ Étape 9 — Checklist rapide

- [x] `python` et `pip` OK — version Frida notée
- [x] ADB OK — `adb devices` → `device`
- [x] `frida-server` lancé — `frida-ps -Uai` liste des apps
- [x] `hello.js` s'injecte sans erreur
- [x] `bypass_root_basic.js` neutralise les checks Java
- [x] `bypass_native.js` neutralise les checks natifs (si nécessaire, validé via `frida-trace`)
- [x] **Option Objection** : `android root disable` fonctionne sur l'app cible
- [x] **Option Medusa** : module `root-bypass` injecté et visible dans les logs
- [x] **Option Magisk** : Zygisk/DenyList configurés si masquage système nécessaire

---

## 📋 Exercices guidés

### Exercice 1 — Environnement (preuves)

```bash
frida --version
python -c "import frida; print(frida.__version__)"
adb devices
frida-ps -Uai
```

**Livrable** : capture d'écran des quatre commandes et leurs résultats.

### Exercice 2 — Test minimal

**Livrable** : `hello.js` injecté sans erreur, log `[+] Script injecté : Java.perform OK` visible.

### Exercice 3 — Bypass Java

**Livrables** :
- Capture **avant** : root détecté dans l'application
- Script `bypass_root_basic.js` utilisé
- Capture **après** : root non détecté
- Logs `[+]` visibles dans la console Frida

### Exercice 4 — Bypass natif

**Livrables** :
- Sortie `frida-trace` identifiant les appels natifs liés au root check
- `bypass_native.js` adapté avec les chemins découverts
- Logs `[+] Blocked ...` visibles

### Exercice 5 — Objection

**Livrables** :
- Commande Objection utilisée
- Invite `<package> on (Android: X) [usb] #` visible
- Résultat de `android root disable` dans la console

---

## 📁 Structure des fichiers du lab

```
lab14-bypass-root-techniques/
├── hello.js                    ← Script de test minimal Frida
├── bypass_root_basic.js        ← Hooks Java (Build.TAGS, File, Runtime, RootBeer)
├── bypass_native.js            ← Hooks natifs C/C++ (open, openat, access, stat, lstat)
├── anti_frida.js               ← Masquage des marqueurs Frida (optionnel)
├── preuves/
│   ├── avant_bypass.png        ← Root détecté
│   ├── apres_bypass.png        ← Root non détecté
│   ├── frida_logs.txt          ← Logs console Frida [+]
│   ├── frida_trace_output.txt  ← Sortie frida-trace natif
│   └── objection_logs.txt      ← Logs console Objection
└── README.md                   ← Ce rapport
```

---

## 📚 Références

- [Frida — Documentation officielle](https://frida.re/docs/home/)
- [Frida Releases (frida-server)](https://github.com/frida/frida/releases)
- [Objection — GitHub](https://github.com/sensepost/objection)
- [RootBeer Sample App](https://github.com/scottyab/rootbeer)
- [Android Platform Tools (ADB)](https://developer.android.com/tools/releases/platform-tools)
- [OWASP MASTG — Testing Root Detection](https://mas.owasp.org/MASTG/techniques/android/MASTG-TECH-0018/)
- [Magisk — GitHub](https://github.com/topjohnwu/Magisk)

---

*Rapport réalisé dans le cadre du cours Sécurité des applications mobiles — ENSA Marrakech*  
*Zakaria Aouinati — Juin 2025*