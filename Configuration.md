# ⚙️ Configuration de ZDefender

ZDefender utilise un fichier JSON pour configurer son comportement. Ce fichier se trouve par défaut dans :

```bash
/etc/zdefender/config.json
```

---

## 🧾 Exemple de configuration

Voici un exemple de fichier `config.json` :

```json
{
  "interfaces": ["eth0"],
  "packet_threshold": 1000,
  "check_interval": 5,
  "block_duration": 300,
  "log_file": "/var/log/zdefender/zdefender.log",
  "log_level": "info",
  "log_mode": "File",
  "service_state": "Active",
  "fortress_mode": false,
  "whitelist": ["127.0.0.1", "::1"]
}
```

---

## 🛠️ Détails des options

| Clé               | Type      | Description |
|------------------|-----------|-------------|
| `interfaces`      | Array     | Liste des interfaces réseau à surveiller (ex: `["eth0", "eth1"]`) |
| `packet_threshold`| Integer   | Seuil de détection en nombre de paquets/seconde |
| `check_interval`  | Integer   | Intervalle entre chaque vérification (en secondes) |
| `block_duration`  | Integer   | Durée pendant laquelle une IP est bloquée (en secondes) |
| `log_file`        | String    | Chemin du fichier de log (si `log_mode` = `File`) |
| `log_level`       | String    | Niveau de log (`error`, `warn`, `info`, `debug`, `trace`) |
| `log_mode`        | String    | Mode de journalisation : `File` ou `SystemdJournal` |
| `service_state`   | String    | État du service au démarrage (`Active`, `Passive`, `Disabled`) |
| `fortress_mode`   | Boolean   | Active ou non le mode forteresse (protection maximale) |
| `whitelist`       | Array     | Liste des IPs à ne jamais bloquer |

---

## 🔒 Mode forteresse

Le mode forteresse est une protection maximale qui se déclenche en cas de pic de trafic anormal. Il peut être :

- activé au démarrage (`"fortress_mode": true`)
- activé/désactivé dynamiquement via la CLI :

```bash
zdefender fortress --enable
zdefender fortress --disable
```

---

## 📝 Niveau de logs

Les logs permettent d’analyser les événements réseau. Utilisez `log_level` pour ajuster la verbosité :

- `error`: erreurs critiques
- `warn`: avertissements
- `info`: informations générales
- `debug`: informations de débogage
- `trace`: détails très fins (pour les développeurs)

---

## 🧪 Exemples personnalisés

### Exemple : surveillance de plusieurs interfaces

```json
"interfaces": ["eth0", "wlan0"]
```

### Exemple : augmentation du seuil de détection

```json
"packet_threshold": 5000
```

### Exemple : changement de journalisation vers `systemd`

```json
"log_mode": "SystemdJournal"
```

---

## ✅ Valider la configuration

Avant de relancer le service, assurez-vous que la configuration JSON est valide :

```bash
jq . /etc/zdefender/config.json
```

Redémarrez ZDefender pour appliquer les changements :

```bash
sudo systemctl restart zdefender
```

---

## 🧩 Configuration avancée (prochainement)

Nous prévoyons d’ajouter :

- des profils de configuration par type de serveur
- la gestion dynamique via API
- des stratégies de blocage personnalisables

---

## 🙌 Besoin d’aide ?

- Ouvrez une issue sur [GitHub](https://github.com/ceketrumdev/Zdefender/issues)
- Rejoignez la [communauté ZDefender](https://github.com/ceketrumdev/Zdefender/discussions)

---

## 🔐 Merci de sécuriser votre système avec ZDefender !
