Très bonne remarque 👍 Quand on aborde **Puppet**, il est essentiel de bien maîtriser la **terminologie**, car elle revient tout le temps dans la documentation, les labs et les échanges techniques. Voici un lexique complet :

---

# 📖 Terminologie Puppet

## 🔹 Concepts de base

* **Puppet** : le moteur de gestion de configuration lui-même.
* **Infrastructure as Code (IaC)** : principe de décrire l’infrastructure dans du code plutôt que de la gérer à la main.
* **Déclaratif** : on décrit *l’état final souhaité*, Puppet décide comment y arriver.

---

## 🔹 Architecture

* **Puppet Master (Server)** : serveur central qui contient les règles de configuration et compile les catalogues pour chaque agent.
* **Puppet Agent** : service installé sur chaque machine à configurer ; il contacte régulièrement le master pour récupérer son catalogue.
* **Node** : une machine (physique, VM, container) gérée par Puppet.

---

## 🔹 Langage Puppet

* **Manifest** (`.pp`) : fichier contenant du code Puppet (DSL) décrivant des ressources et configurations.
* **site.pp** : fichier principal, souvent point d’entrée des règles sur le master.
* **Resource** : unité de base dans Puppet (package, file, service, user, etc.).
  Exemple :

  ```puppet
  package { 'nginx':
    ensure => installed,
  }
  ```
* **Type** : catégorie de ressource (ex. `package`, `service`, `file`).
* **Attribute** : propriété d’un type (ex. `ensure => present`, `content => "..."`).

---

## 🔹 Structuration

* **Class** : regroupement de ressources logiques et réutilisables.
  Exemple :

  ```puppet
  class apache {
    package { 'apache2': ensure => installed }
    service { 'apache2': ensure => running }
  }
  ```
* **Define (définition)** : similaire à une fonction, permet de créer des ressources réutilisables et paramétrables.
* **Module** : ensemble organisé de manifests, templates, fichiers et classes, distribué souvent via **Puppet Forge**.
* **Node definition** : bloc spécifique appliqué à un nœud particulier.

---

## 🔹 Données et inventaire

* **Facter** : outil intégré qui collecte des *facts* (informations système : OS, IP, RAM, hostname, etc.).
* **Fact** : donnée spécifique sur une machine (exemple : `osfamily=Debian`).
* **Hiera** : système hiérarchique de gestion de variables (externalisation des données de config).

---

## 🔹 Compilation et exécution

* **Catalog** : fichier compilé par le Puppet Master qui contient l’ensemble des ressources qu’un agent doit appliquer.
* **Run** : cycle d’exécution Puppet (par défaut toutes les 30 min) où l’agent vérifie sa conformité.
* **Idempotence** : exécuter plusieurs fois le même manifeste ne change rien si la machine est déjà conforme.

---

## 🔹 Outils complémentaires

* **Puppet Forge** : dépôt communautaire de modules prêts à l’emploi.
* **PuppetDB** : base de données qui stocke les facts, inventaires et rapports.
* **Bolt** : outil Puppet *agentless*, exécute des tâches ad hoc via SSH/WinRM.

---

# 🔄 Résumé en tableau

| Terme             | Définition                                             |
| ----------------- | ------------------------------------------------------ |
| **Manifest**      | Fichier `.pp` décrivant des ressources                 |
| **site.pp**       | Point d’entrée principal des règles                    |
| **Resource**      | Élément géré (package, service, fichier, etc.)         |
| **Type**          | Catégorie de ressource (`file`, `package`, `service`…) |
| **Attribute**     | Propriété d’un type (`ensure`, `content`…)             |
| **Class**         | Regroupement de ressources réutilisables               |
| **Module**        | Paquet de manifests, fichiers et templates             |
| **Facter / Fact** | Inventaire système (OS, IP, RAM, etc.)                 |
| **Hiera**         | Gestion hiérarchique de données externes               |
| **Catalog**       | Plan compilé envoyé par le Master à l’Agent            |
| **Puppet Forge**  | Dépôt officiel de modules                              |
| **PuppetDB**      | Base de données pour inventaire et reporting           |

---

👉 Ma question : tu veux que je t’explique ces **termes un par un avec un exemple concret (mini-code Puppet)** pour chacun, comme si c’était un lexique illustré ?
