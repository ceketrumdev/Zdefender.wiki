# 🚀 Installation de ZDefender

Bienvenue dans la section d’installation de **ZDefender**. Ce guide vous accompagne pas à pas pour installer l’outil sur un système Linux compatible.

---

## 🧰 Prérequis

Avant de commencer, assurez-vous que votre système possède les éléments suivants :

- ✅ Distribution Linux (testé sur **Ubuntu 20.04+**, **Debian 11+**, **CentOS 8+**)
- ✅ [Rust](https://www.rust-lang.org/) >= **1.56** installé
- ✅ `libpcap-dev` pour la capture de paquets réseau
- ✅ `build-essential` pour la compilation
- ✅ Droits administrateur (sudo)

---

## ⚡ Installation automatique

Cette méthode installe ZDefender avec toutes les étapes en une seule commande via le script `install.sh`.

```bash
# Cloner le dépôt
git clone https://github.com/ceketrumdev/Zdefender.git
cd Zdefender

# Lancer le script d’installation
sudo ./install.sh

# Vérifier que le service fonctionne
sudo systemctl status zdefender
```

---

## 🛠️ Installation manuelle

Si vous préférez un contrôle total ou si vous ne pouvez pas exécuter de script, suivez ces étapes :

### 1. Compiler le binaire

```bash
cargo build --release
```

### 2. Installer le binaire

```bash
sudo cp target/release/zdefender /usr/local/bin/
```

### 3. Créer les répertoires de configuration et de logs

```bash
sudo mkdir -p /etc/zdefender
sudo mkdir -p /var/log/zdefender
```

### 4. Copier la configuration par défaut

```bash
sudo cp config/default.json /etc/zdefender/config.json
```

### 5. Installer le service systemd

```bash
sudo cp config/zdefender.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable zdefender
sudo systemctl start zdefender
```

### 6. Vérifier le statut du service

```bash
sudo systemctl status zdefender
```

---

## 🏗️ Compilation avec le support `systemd-journal` (optionnel)

Pour utiliser la journalisation via `systemd-journal`, compilez avec la fonctionnalité dédiée :

```bash
cargo build --release --features systemd
```

Ensuite, modifiez le fichier de configuration :

```bash
sudo sed -i 's/"log_mode": "File"/"log_mode": "SystemdJournal"/' /etc/zdefender/config.json
```

---

## ✅ Étapes suivantes

- Configurez ZDefender : [Voir la page Configuration](./Configuration)
- Lancez votre première session de protection avec `zdefender start`
- Explorez les options CLI : `zdefender --help`

---

## ❓ En cas de problème

- Consultez le journal système : `journalctl -u zdefender.service`
- Vérifiez les logs : `/var/log/zdefender/zdefender.log`
- Ouvrez une [issue GitHub](https://github.com/ceketrumdev/Zdefender/issues)
- Ou posez votre question dans [Discussions](https://github.com/ceketrumdev/Zdefender/discussions)

---

## 🛡️ Merci d'utiliser ZDefender !

Nous espérons que cette solution renforcera la sécurité de vos systèmes. Contributions et retours sont les bienvenus 🙌
