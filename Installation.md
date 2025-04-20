# 🚀 Installation de ZDefender

ZDefender est conçu pour s’exécuter sur des systèmes Linux avec Rust. Voici deux méthodes d’installation : automatique et manuelle.

---

## 📦 Prérequis

- Linux (testé sur Ubuntu 20.04+, Debian 11+, CentOS 8+)
- Rust ≥ 1.56
- `libpcap-dev`
- `build-essential`

---

## ⚙️ Installation automatique

```bash
git clone https://github.com/ceketrumdev/Zdefender.git
cd zdefender
sudo ./install.sh
sudo systemctl status zdefender