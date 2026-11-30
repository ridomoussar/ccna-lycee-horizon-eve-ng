# Lycée Horizon — réseau de campus multi-bâtiments

**Projet de laboratoire CCNA · EVE-NG · Réseaux d’entreprise**

Conception d’un réseau pédagogique pour un lycée fictif réparti sur deux bâtiments. La maquette organise les usages par VLAN, prévoit le routage inter-VLAN, l’adressage des postes et une sortie WAN vers un ISP simulé. Elle sert à étudier l’architecture, la configuration et la validation d’un réseau de campus.

> **Statut :** la configuration initiale de la maquette ainsi que l’ajout du NAT sur `R1-LYCEE` et du service DHCP WAN sur `R1-ISP` sont déclarés réalisés. Les tests de connectivité de bout en bout et leurs preuves ne sont pas encore documentés dans ce dépôt. Les fichiers `*.example.cfg` sont des modèles, pas des exports de la maquette.

## Architecture

![Topologie logique du lycée Horizon](images/topologie-lycee-horizon.png)

Le routeur `R1-LYCEE` assure le routage inter-VLAN par sous-interfaces 802.1Q et réalise le NAT/PAT vers le réseau WAN du lab. Le commutateur cœur relie les commutateurs d’accès des bâtiments administratif et pédagogique. `R1-ISP` fournit une adresse WAN par DHCP et relie le lab à un sous-réseau externe simulé destiné aux tests.

Le scénario est fictif. Les adresses utilisées sont des réseaux privés ou des plages réservées à la documentation. Il ne représente pas l’infrastructure d’un établissement réel.

### Segmentation et adressage proposé

| VLAN | Usage | Sous-réseau | Passerelle prévue |
|---:|---|---|---|
| 10 | Administration | `10.10.10.0/24` | `10.10.10.1` |
| 20 | Personnel | `10.10.20.0/24` | `10.10.20.1` |
| 30 | Élèves | `10.10.30.0/23` | `10.10.30.1` |
| 40 | Serveurs | `10.10.40.0/24` | `10.10.40.1` |
| 99 | Gestion réseau | `10.10.99.0/24` | `10.10.99.1` |
| 999 | Natif | `n/d` | `n/d` |
| WAN | R1-LYCEE ↔ R1-ISP | `198.51.100.0/24` | Bail DHCP de lab ; R1-ISP : `198.51.100.1` |
| Réseau de test | R1-ISP ↔ serveur de test | `203.0.113.0/24` | R1-ISP : `203.0.113.1` |

Ces préfixes décrivent le scénario et les exemples fournis. Ils doivent être ajustés si la maquette EVE-NG exécutée utilise un plan différent. Le pool DHCP de l’ISP exclut les adresses `198.51.100.1` à `198.51.100.20` ; l’adresse WAN exacte obtenue par `R1-LYCEE` reste à relever.

## Objectifs techniques

- Segmenter le campus en VLAN Administration, Personnel, Élèves, Serveurs et Gestion.
- Transporter les VLAN sur les trunks 802.1Q entre le routeur et les commutateurs.
- Fournir le routage inter-VLAN par router-on-a-stick.
- Obtenir dynamiquement une adresse WAN auprès du serveur DHCP de `R1-ISP`.
- Traduire les adresses sources du campus avec NAT/PAT vers le réseau WAN de laboratoire.
- Définir et vérifier les règles de filtrage entre VLAN avant de les présenter comme actives.
- Tester les chemins autorisés, l’adressage DHCP, la route par défaut et les traductions NAT.

Le DHCP destiné aux postes du LAN est un point distinct du DHCP WAN. Son emplacement et son état doivent être précisés après inspection de la maquette.

## Équipements logiques

| Nœud | Rôle |
|---|---|
| `R1-LYCEE` | Passerelles inter-VLAN, NAT/PAT, client DHCP côté WAN |
| `R1-ISP` | ISP simulé, serveur DHCP WAN, routage vers le réseau de test |
| `SW-CORE-A` | Distribution du campus et liens trunks |
| `SW-ADM` | Accès au bâtiment administratif |
| `SW-PED` | Accès au bâtiment pédagogique |
| VPCS / serveur de test | Clients et destination de test dans EVE-NG |

Les interfaces et les noms d’images Cisco varient selon l’installation EVE-NG ; les numéros de ports exacts ne sont donc pas présentés comme vérifiés.

## Reproduire et valider le lab

1. Recréer les nœuds et les liaisons représentés dans EVE-NG avec des images auxquelles tu as légalement accès.
2. Vérifier le câblage et adapter les interfaces des modèles de configuration.
3. Configurer les VLAN, les trunks, les passerelles inter-VLAN, le client DHCP WAN et le service DHCP sur `R1-ISP`.
4. Générer un trafic sortant depuis un client du campus vers le serveur de test pour vérifier les traductions NAT/PAT.
5. Enregistrer les sorties des tests listés dans [`tests/validation.md`](tests/validation.md), puis ajouter des preuves anonymisées dans `evidence/` en suivant le [guide des captures et preuves](evidence/README.md).

Les résultats de test n’apparaissent pas comme réussis avant qu’une preuve issue de la maquette soit ajoutée. La topologie Mermaid éditable est dans [`images/topologie-lycee-horizon.mmd`](images/topologie-lycee-horizon.mmd) ; les choix de conception sont détaillés dans [`docs/architecture.md`](docs/architecture.md) et [`docs/decisions.md`](docs/decisions.md).

## Structure du dépôt

```text
.
├── README.md
├── docs/                 # Architecture et décisions de conception
├── configs/              # Modèles IOS génériques, à adapter
├── tests/                # Plan de validation et résultats à consigner
├── evidence/             # Emplacement des preuves issues d’EVE-NG
└── images/               # Topologie PNG et source Mermaid
```

## Limites et sécurité

Il s’agit d’un lab pédagogique, pas d’une conception prête pour la production. Les configurations exemples ne doivent pas être confondues avec des configurations exportées de la maquette. Les images Cisco, licences et fichiers propriétaires EVE-NG ne sont pas inclus. Aucun identifiant ou secret réel ne doit être publié.
