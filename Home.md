---

# 🛡️ Bienvenue sur le Wiki de ZDefender

**ZDefender** est une solution open-source de protection DDoS pour Linux, écrite en Rust. Elle fournit une analyse réseau en temps réel, une réponse automatique aux attaques, un système de confiance des IPs, et une journalisation détaillée.

Ce Wiki a pour but de documenter le fonctionnement, l’installation, la configuration et les meilleures pratiques pour utiliser **ZDefender** efficacement.

---

## 🧭 Sommaire

- [⚙️ Installation](./Installation)
- [🔧 Configuration](./Configuration)
- [🖥️ Utilisation CLI](./Utilisation-CLI)
- [📚 API & Bibliothèque Rust](./API)
- [📝 Journalisation](./Journalisation)
- [🛠️ Développement & Contribuer](./Contribuer)
- [💬 FAQ & Discussions](https://github.com/ceketrumdev/Zdefender/discussions)

---

## ✨ Nouveautés dans la version 0.1.3

La version **0.1.3** introduit plusieurs améliorations majeures :

- **Mode forteresse amélioré** : Protection renforcée avec whitelist automatique pour les connexions établies.
- **Système de confiance des IPs** : Les scores de confiance sont calculés en fonction du comportement, de la région et de l'historique des connexions.
- **Statistiques en temps réel** : Visualisez les métriques de sécurité et les connexions établies directement via l'interface CLI.
- **Commande de sécurisation rapide** : Verrouillez rapidement votre serveur en cas d'urgence avec une commande simple.
- **Configuration avancée des régions** : Personnalisez les scores de confiance par région pour mieux adapter ZDefender à vos besoins.

Pour plus de détails sur ces fonctionnalités, consultez la [section Fonctionnalités](#fonctionnalités) ou le [README.md](README.md).

---

## 🤝 Rejoindre la communauté

Nous utilisons [GitHub Discussions](https://github.com/ceketrumdev/Zdefender/discussions) comme espace communautaire. Vous pouvez :

- Poser des **questions** sur ZDefender ou sur les concepts de protection DDoS
- Partager des **idées de fonctionnalités**
- Signaler un **problème ou une amélioration**
- Échanger sur la **cybersécurité** et les bonnes pratiques

### Pour commencer :
👉 Présentez-vous [dans ce fil de discussion](https://github.com/ceketrumdev/Zdefender/discussions) et dites-nous comment vous comptez utiliser ZDefender !

---

## 🧠 Objectifs de ZDefender

- 🔐 Renforcer la résilience des serveurs Linux contre les attaques DDoS
- 🚀 Fournir une solution légère, modulaire et configurable
- 📦 Rester simple à installer et intégrer
- ❤️ Être maintenue et améliorée par la communauté

---

## 🔍 Fonctionnalités principales

Voici un aperçu des fonctionnalités clés de ZDefender :

- **🔍 Détection multi-couches** : Analyse sophistiquée des paquets et statistiques de trafic.
- **🏰 Mode forteresse amélioré** : Protection renforcée avec whitelist automatique pour les connexions établies.
- **🚫 Blocage intelligent** : Durée de blocage adaptée selon la gravité de l'attaque.
- **⚖️ Limitation de débit** : Régulation du flux pour les comportements suspects.
- **📊 Statistiques en temps réel** : Visualisation des métriques de sécurité et connexions établies.
- **💯 Système de confiance des IPs** : Score calculé en fonction du comportement, région et historique.
- **📝 Journalisation flexible** : Support des fichiers de logs classiques et systemd-journal.
- **🔒 Sécurisation automatique** : Commande pour verrouiller rapidement le serveur en cas d'urgence.

Pour une description complète des fonctionnalités, consultez la [section Fonctionnalités](https://github.com/ceketrumdev/Zdefender#-fonctionnalités) dans le README.

---

## 📌 Remarques

> Ce projet est encore en développement actif (v0.1.3). Certaines fonctionnalités peuvent évoluer rapidement. N’hésitez pas à suivre le dépôt, ouvrir des issues, ou proposer des pull requests.

---

## 📄 Licence

ZDefender est distribué sous licence [MIT](https://opensource.org/licenses/MIT).

---

## 🙏 Remerciements

Merci à tous les contributeurs et utilisateurs qui ont aidé à faire de ZDefender une solution robuste et fiable. Votre soutien et vos retours sont essentiels pour continuer à améliorer ce projet.

---

Pour plus d'informations, consultez le [README.md](README.md) ou explorez les autres sections du wiki.

---

### Liens utiles :
- [Documentation de l'API](./API)
- [Guide de configuration](./Configuration)
- [FAQ & Discussions](https://github.com/ceketrumdev/Zdefender/discussions)
- [Contribuer au projet](./Contribuer)

---