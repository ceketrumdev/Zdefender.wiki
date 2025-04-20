# API Documentation 📚

Ce document décrit l'API publique de **[ZDefender](https://github.com/ceketrumdev/Zdefender)**, un système avancé de protection contre les attaques DDoS. Il est conçu pour être utilisé comme bibliothèque dans des applications Rust ou via une [interface CLI](#-utilisation).


## Table des matières

- [Introduction](#introduction)
- [Modules principaux](#modules-principaux)
- [Structures de données](#structures-de-données)
- [API publique](#api-publique)
  - [ProtectionManager](#protectionmanager)
    - [Méthodes principales](#méthodes-principales)
  - [PacketInfo](#packetinfo)
  - [Actions](#actions)
- [Exemple d'utilisation](#exemple-dutilisation)
- [Configuration](#configuration)
- [Journalisation](#journalisation)
- [Support et assistance](#support-et-assistance)

---

## Introduction

L'API de ZDefender permet aux développeurs d'intégrer ses fonctionnalités de détection et de mitigation des attaques DDoS dans leurs propres applications. Elle expose des structures de données et des méthodes pour analyser le trafic réseau, appliquer des stratégies de protection et journaliser les événements.

Si vous rencontrez des problèmes lors de l'utilisation de l'API, consultez la [section des problèmes connus](#support-et-assistance) ou ouvrez une [discussion sur GitHub](https://github.com/ceketrumdev/Zdefender/discussions).

---

## Modules principaux

L'API est organisée en plusieurs modules, chacun correspondant à une responsabilité spécifique :

- **[`models.rs`](https://github.com/ceketrumdev/Zdefender/blob/master/src/models.rs)**: Définit les structures de données fondamentales.
- **[`log_mode.rs`](https://github.com/ceketrumdev/Zdefender/blob/master/src/log_mode.rs)**: Gère les modes de journalisation (fichier ou systemd-journal).
- **[`config.rs`](https://github.com/ceketrumdev/Zdefender/blob/master/src/config.rs)**: Charge et valide la configuration du système.
- **[`protection.rs`](https://github.com/ceketrumdev/Zdefender/blob/master/src/protection.rs)**: Coordonne les stratégies de protection.
- **[`analyzer.rs`](https://github.com/ceketrumdev/Zdefender/blob/master/src/analyzer.rs)**: Analyse le trafic réseau en temps réel.
- **[`packet_inspection.rs`](https://github.com/ceketrumdev/Zdefender/blob/master/src/packet_inspection.rs)**: Inspecte les paquets pour détecter des anomalies.
- **[`detect_attacks.rs`](https://github.com/ceketrumdev/Zdefender/blob/master/src/detect_attacks.rs)**: Implémente les algorithmes de détection des attaques.
- **[`defender.rs`](https://github.com/ceketrumdev/Zdefender/blob/master/src/defender.rs)**: Applique les actions de défense (blocage, limitation de débit, etc.).

---

## Structures de données

### PacketInfo

Représente les informations extraites d'un paquet réseau.

```rust
pub struct PacketInfo {
    pub source_ip: String,
    pub destination_ip: String,
    pub protocol: String,
    pub packet_size: usize,
    pub timestamp: u64,
}
```

### Action

Enumération des actions possibles prises par le système.

```rust
pub enum Action {
    Drop, // Supprimer le paquet
    Block(String, Duration), // Bloquer une IP pendant une durée donnée
    RateLimit(String), // Limiter le débit pour une IP
    None, // Aucune action nécessaire
}
```

Pour plus de détails sur les actions, consultez la [section Actions](#actions).

---

## API publique

### ProtectionManager

Le `ProtectionManager` est le point d'entrée principal pour interagir avec l'API de ZDefender. Il coordonne l'analyse du trafic, la détection des anomalies et les actions de défense.

#### Méthodes principales

| Méthode | Description | Signature |
|---------|-------------|-----------|
| [`new`](#nouvelle-instance) | Crée une nouvelle instance de `ProtectionManager`. | `pub async fn new(config: Arc<RwLock<Config>>, report_tx: mpsc::Sender<Report>) -> Self` |
| [`set_thresholds`](#configuration-des-seuils) | Configure les seuils de détection. | `pub fn set_thresholds(&mut self, packet_threshold: f64, syn_ack_ratio: f64)` |
| [`process_packet`](#traitement-de-paquet) | Traite un paquet et retourne une action si nécessaire. | `pub fn process_packet(&self, packet: PacketInfo) -> Option<Action>` |
| [`reload_config`](#rechargement-de-la-configuration) | Recharge la configuration depuis le fichier JSON. | `pub async fn reload_config(&mut self)` |

---

### PacketInfo

La structure `PacketInfo` est utilisée pour représenter un paquet réseau analysé. Elle contient des informations essentielles telles que l'IP source, l'IP destination, le protocole et la taille du paquet.

Pour plus de détails, consultez la [documentation complète](https://github.com/ceketrumdev/Zdefender/blob/master/src/models.rs).

---

### Actions

Les actions possibles sont définies dans l'énumération `Action`. Elles incluent :

- **`Drop`**: Supprime immédiatement un paquet suspect.
- **`Block`**: Ajoute une IP à la liste noire pour une durée spécifiée.
- **`RateLimit`**: Limite le débit pour une IP donnée.
- **`None`**: Indique qu'aucune action n'est nécessaire.

Pour plus d'exemples d'utilisation des actions, consultez la [section Exemple d'utilisation](#exemple-dutilisation).

---

## Exemple d'utilisation

Voici un exemple d'intégration de ZDefender dans une application Rust :

```rust
use zdefender::{ProtectionManager, PacketInfo, Action, LogMode};
use std::sync::Arc;
use tokio::sync::{mpsc, RwLock};

#[tokio::main]
async fn main() {
    // Initialiser les canaux de communication
    let (report_tx, mut report_rx) = mpsc::channel(100);

    // Charger la configuration
    let config = Arc::new(RwLock::new(Config::default()));

    // Initialiser le gestionnaire de protection
    let mut protection = ProtectionManager::new(config, report_tx).await;

    // Configurer les seuils de détection
    protection.set_thresholds(1000.0, 0.8);

    // Simuler un paquet réseau
    let packet = PacketInfo {
        source_ip: "192.168.1.1".to_string(),
        destination_ip: "192.168.1.2".to_string(),
        protocol: "TCP".to_string(),
        packet_size: 64,
        timestamp: 1234567890,
    };

    // Traiter le paquet
    if let Some(action) = protection.process_packet(packet) {
        match action {
            Action::Drop => println!("Paquet supprimé."),
            Action::Block(ip, duration) => println!("IP {} bloquée pour {:?}", ip, duration),
            Action::RateLimit(ip) => println!("Limitation de débit pour l'IP {}", ip),
            Action::None => println!("Aucune action nécessaire."),
        }
    }
}
```

Pour plus d'exemples, consultez la [section Utilisation](#-utilisation) dans le README.

---

## Configuration

La configuration de ZDefender est définie dans un fichier JSON. Les options principales incluent :

| Option | Description | Valeur par défaut |
|--------|-------------|------------------|
| `interfaces` | Interfaces réseau à surveiller | `["eth0"]` |
| `packet_threshold` | Seuil de paquets par seconde | `1000` |
| `check_interval` | Intervalle de vérification (secondes) | `5` |
| `block_duration` | Durée de blocage (secondes) | `300` |
| `log_mode` | Mode de journalisation (`File` ou `SystemdJournal`) | `File` |
| `fortress_mode` | Mode forteresse activé | `false` |
| `whitelist` | IPs à ne jamais bloquer | `["127.0.0.1", "::1"]` |

Pour plus de détails sur la configuration, consultez la [section Configuration](#-configuration) dans le README.

---

## Journalisation

ZDefender prend en charge deux modes de journalisation :

- **Fichier**: Les logs sont écrits dans un fichier classique (`/var/log/zdefender/zdefender.log` par défaut).
- **SystemdJournal**: Les logs sont envoyés à `systemd-journal`.

Pour activer le support `SystemdJournal`, compilez le projet avec la feature `systemd` :

```bash
cargo build --release --features systemd
```

Ensuite, configurez le mode de journalisation dans le fichier JSON :

```json
"log_mode": "SystemdJournal"
```

Pour plus d'informations sur la journalisation, consultez la [section Journalisation](#-journalisation) dans le README.

---

## Support et assistance

Si vous rencontrez des problèmes ou avez des questions sur l'API, voici quelques ressources utiles :

- **[Discussions GitHub](https://github.com/ceketrumdev/Zdefender/discussions)**: Posez vos questions ou partagez vos idées ici.
- **[Issues GitHub](https://github.com/ceketrumdev/Zdefender/issues)**: Signalez des bugs ou demandez des fonctionnalités.
- **[Documentation complète](https://github.com/ceketrumdev/Zdefender/wiki)**: Consultez le wiki pour des guides détaillés.

---