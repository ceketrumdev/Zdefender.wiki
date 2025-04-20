# 🖥️ Utilisation de la CLI ZDefender

ZDefender propose une interface en ligne de commande (CLI) complète pour gérer la protection DDoS, surveiller l'état du système et effectuer des actions administratives.

---

## ▶️ Commandes de base

### Démarrer le service

```bash
zdefender start
```

### Démarrer en arrière-plan (daemon)

```bash
zdefender start --daemon
```

### Arrêter le service

```bash
zdefender stop
```

### Recharger la configuration à chaud

```bash
zdefender reload
```

---

## 🔍 Statut et surveillance

### Voir le statut du service

```bash
zdefender status
```

Affiche l'état actuel du service, les interfaces surveillées.

### Obtenir des statistiques détaillées

```bash
zdefender stats
```

Montre les statistiques d’analyse des paquets, attaques détectées, IP bloquées, etc.

---

## 🏰 Mode Forteresse

Le mode forteresse permet de renforcer immédiatement la sécurité réseau en cas d’attaque DDoS massive.

### Activer le mode forteresse

```bash
zdefender fortress --enable
```

### Désactiver le mode forteresse

```bash
zdefender fortress --disable
```

---

## 🔄 Reconfiguration dynamique

### Recharger les règles sans redémarrer

```bash
zdefender reload
```

Permet de recharger la configuration JSON après modification, sans stopper la protection.

---

## 🧪 Mode test / debug

### Lancer en mode debug (verbeux)

```bash
zdefender --debug
```

Affiche des logs détaillés en console pour le développement et la détection d’erreurs.

---

## 💡 Astuces

- Utilisez `systemctl` pour intégrer ZDefender au démarrage :

```bash
sudo systemctl enable zdefender
sudo systemctl start zdefender
```

- Surveillez les logs système :

```bash
journalctl -u zdefender -f
```

---

## 🧩 Commandes à venir

- Visualisation des IP bloquées
- Suppression manuelle d’une IP de la liste de blocage
- Simulation d’attaques pour test

---

## ❓ Besoin d’aide

```bash
zdefender --help
```

Ou consultez la documentation en ligne et la [communauté GitHub](https://github.com/ceketrumdev/Zdefender/discussions).

---

## 🚀 Merci d’utiliser ZDefender pour sécuriser vos infrastructures !
