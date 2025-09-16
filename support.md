---
marp: true
title: Puppet
theme: utopios
paginate: true
author: Mohamed Aijjou
header: "![h:70px](https://utopios-marp-assets.s3.eu-west-3.amazonaws.com/logo_blanc.svg)"
footer: "Utopios® Tous droits réservés"
---


<!-- _class: lead -->
<!-- _paginate: false -->

# Puppet

---

## Sommaire

  1. Définitions et historique 
  3. Concepts Puppet
  2. Utiliser Puppet
  4. Les modules
  5. Le Puppet Master
  6. Manipulations de base
  7. Classification des noeuds
  8. Utilisation de Bolt
  9. Gérer son code


</div>

--- 


<!-- _class: lead -->
<!-- _paginate: false -->

## Définitions et historique

---

## Définitions et historique 

### Qu'est-ce que la configuration automatisée ?


<div style="font-size:30px">

- La **configuration automatisée** (ou *automated configuration management*) est une pratique qui consiste à utiliser des outils et des scripts pour installer, configurer et maintenir automatiquement les systèmes informatiques (serveurs, applications, réseaux, conteneurs, etc.), plutôt que de le faire manuellement.

- En d’autres termes, c’est une approche qui permet de **décrire l’état souhaité d’une infrastructure ou d’un service dans des fichiers de configuration**, puis de laisser un outil appliquer et maintenir cet état.

</div>

---

## Définitions et historique 

### Qu'est-ce que la configuration automatisée ?


<div style="font-size:28px">

###  Objectifs

* **Éliminer les interventions manuelles** sources d’erreurs et de pertes de temps.
* **Assurer la cohérence** entre différents environnements (développement, test, production).
* **Accélérer les déploiements** en automatisant les étapes répétitives.
* **Faciliter la traçabilité et la reproductibilité** des configurations (infrastructure as code).
* **Réduire les coûts** liés à l’administration et aux erreurs humaines.

</div>

---

## Définitions et historique 

### Qu'est-ce que la configuration automatisée ?


<div style="font-size:28px">

### 🔧 Outils de configuration automatisée

* **Puppet** (déclaratif, modèle maître/agent).
* **Chef** (recettes en Ruby).
* **Ansible** (playbooks YAML, sans agent, basé sur SSH).
* **SaltStack** (modèle maître/minion, ou sans maître).
* **Terraform** (plutôt pour le provisionnement, mais souvent utilisé avec les outils ci-dessus).


</div>

---

## Définitions et historique 

### Qu'est-ce que la configuration automatisée ?


<div style="font-size:28px">

###  Approches

* **Impérative** : on décrit *comment* atteindre l’état final (suite d’instructions).
  👉 Exemple : script shell qui installe Apache, copie un fichier de config, démarre le service.
* **Déclarative** : on décrit *l’état final souhaité*, et l’outil se charge d’y parvenir.
  👉 Exemple Puppet/Ansible : “le service Apache doit être installé, activé et démarré”.


</div>

---

## Définitions et historique 

### Qu'est-ce que la configuration automatisée ?


<div style="font-size:28px">

### 🕰️ Historique rapide

* **Années 1990** : administration manuelle (scripts shell, batch).
* **Années 2000** : apparition d’outils comme CFEngine, puis Puppet et Chef.
* **Années 2010** : montée en puissance d’Ansible, SaltStack, Terraform → *Infrastructure as Code*.
* **Aujourd’hui** : la configuration automatisée est une **pratique standard en DevOps** et dans le Cloud.


</div>

---

### Définitions et historique 

#### Qu'est-ce que la configuration automatisée ?


<div style="font-size:22px">

###  Exemple concret

Avec **Ansible**, on peut écrire un playbook YAML comme suit :

```yaml
- hosts: webservers
  tasks:
    - name: Installer Apache
      apt:
        name: apache2
        state: present

    - name: Démarrer le service Apache
      service:
        name: apache2
        state: started
        enabled: yes
```

👉 Ici, l’outil garantit que **Apache est installé et actif** sur toutes les machines ciblées, sans intervention manuelle.
</div>

---

## Définitions et historique 

#### Les deux types de système de configuration automatisée


<div style="font-size:40px">
<br>

On distingue généralement **deux grands types de systèmes de configuration automatisée**, qui correspondent à la manière dont les outils fonctionnent et interagissent avec les machines.

</div>

---


## Définitions et historique 

#### Les deux types de système de configuration automatisée


<div style="font-size:23px">

### 1️⃣ **Systèmes avec agent (agent-based)**

Ces systèmes installent un **agent logiciel** sur chaque machine à configurer.

* L’agent communique régulièrement avec un **serveur maître** (master) pour récupérer la configuration.
* Le serveur central contient les règles, manifestes, ou recettes qui décrivent l’état désiré.
* L’agent applique localement les changements et rapporte son état au maître.

### ✔️ Avantages

* Gestion centralisée.
* Automatisation continue (l’agent vérifie régulièrement si la machine est conforme).
* Adapté aux environnements très grands et hétérogènes.
</div>

---


## Définitions et historique 

#### Les deux types de système de configuration automatisée


<div style="font-size:25px">

### 1️⃣ **Systèmes avec agent (agent-based)**

### ❌ Inconvénients

* Installation et gestion des agents.
* Plus complexe à mettre en place (PKI, certificats, communication).

### 🔧 Exemples

* **Puppet** (agent ↔ maître, communication SSL).
* **Chef** (client ↔ serveur).
* **SaltStack** (minions ↔ master, mais peut fonctionner sans agent).

</div>

---

## Définitions et historique 

#### Les deux types de système de configuration automatisée


<div style="font-size:25px">

### 2️⃣ **Systèmes sans agent (agentless)**

Ces systèmes n’installent rien sur la machine cible.

* Ils utilisent des protocoles standards déjà présents comme **SSH** (Linux) ou **WinRM** (Windows).
* L’outil envoie directement les instructions depuis la machine de contrôle aux machines cibles.

### ✔️ Avantages

* Mise en place plus simple (pas besoin d’agent).
* Facile à adopter pour des environnements dynamiques (Cloud, containers).
* Souvent plus léger.

</div>

---

## Définitions et historique 

#### Les deux types de système de configuration automatisée


<div style="font-size:25px">

### 2️⃣ **Systèmes sans agent (agentless)**

### ❌ Inconvénients

* Pas de vérification automatique en continu (sauf si on relance régulièrement les playbooks).
* Dépendance au réseau et à l’accès SSH/WinRM.

### 🔧 Exemples

* **Ansible** (100% agentless).
* **Salt SSH** (mode sans agent de SaltStack).


</div>

---

## Définitions et historique 

#### Les deux types de système de configuration automatisée


<div style="font-size:25px">

###  Synthèse

| Type de système | Fonctionnement                                                   | Exemple d’outils        | Avantages                                  | Inconvénients                             |
| --------------- | ---------------------------------------------------------------- | ----------------------- | ------------------------------------------ | ----------------------------------------- |
| **Avec agent**  | Agent installé sur chaque machine qui contacte le serveur maître | Puppet, Chef, SaltStack | Vérification continue, gestion centralisée | Complexité, gestion des agents            |
| **Sans agent**  | Communication via SSH/WinRM sans installation locale             | Ansible, Salt SSH       | Simple, rapide, pas d’agent                | Pas de contrôle continu, dépend du réseau |

</div>

---

## Définitions et historique 

### Présentation de Puppet


<div style="font-size:30px">

###  Puppet – Présentation

####  Définition

**Puppet** est un outil de **configuration automatisée** et de **gestion d’infrastructure**.
Il permet de décrire **l’état souhaité** d’un système (packages, services, fichiers, utilisateurs, etc.) dans des fichiers de configuration déclaratifs (*manifests*), puis de s’assurer que cet état est appliqué et maintenu sur les machines.

👉 Puppet repose sur le principe **Infrastructure as Code (IaC)**.

</div>

---

### Définitions et historique 

#### Présentation de Puppet


<div style="font-size:19px">

###  Puppet – Présentation

####  Fonctionnement

Puppet fonctionne principalement selon un modèle **maître / agent** :

1. **Serveur maître (Puppet Master)**

   * Centralise les règles et manifestes.
   * Compile les configurations en catalogues pour chaque agent.
2. **Agents (Puppet Agent)**

   * Installés sur les machines à configurer.
   * Contactent régulièrement le maître (par défaut toutes les 30 minutes).
   * Appliquent le catalogue reçu et remontent leur état.

👉 Communication sécurisée par SSL/TLS (certificats).

⚡ Puppet peut aussi fonctionner en mode **agentless** via la commande `puppet apply` (utile pour tester en local ou petites infrastructures).

</div>

---

## Définitions et historique 

### Présentation de Puppet


<div style="font-size:25px">

###  Puppet – Présentation

## 🔹 Architecture simplifiée

```
[ Puppet Master ]  ← (Catalogues/Manifests) →  [ Agents : Serveurs/VMs/Containers ]
```

</div>

---

## Définitions et historique 

### Présentation de Puppet


<div style="font-size:25px">

###  Puppet – Présentation

####  Fichiers et concepts clés

* **Manifestes (`.pp`)** : fichiers qui décrivent l’état désiré.
* **site.pp** : point d’entrée principal des configurations.
* **Modules** : regroupement de manifests, templates, fichiers, variables.
* **Ressources** : briques de base (package, service, file, user, etc.).
* **Classes** : regroupement de ressources pour réutilisation.
* **Hiera** : système de gestion hiérarchique de données externes (variables, secrets, etc.).

</div>

---

## Définitions et historique 

### Présentation de Puppet


<div style="font-size:20px">

###  Puppet – Présentation

#### 🔹 Exemple simple de manifeste Puppet

```puppet
# site.pp
node 'webserver' {
  package { 'apache2':
    ensure => installed,
  }

  service { 'apache2':
    ensure => running,
    enable => true,
  }

  file { '/var/www/html/index.html':
    ensure  => file,
    content => "Hello depuis Puppet !\n",
  }
}
```

👉 Résultat : Puppet va **installer Apache2**, **s’assurer que le service est démarré et activé au boot**, et **créer la page d’accueil**.

</div>

---

## Définitions et historique 

### Présentation de Puppet


<div style="font-size:27px">

###  Puppet – Présentation

### Avantages de Puppet

* **Déclaratif** → on décrit l’état final, Puppet gère le "comment".
* **Idempotent** → exécuter plusieurs fois le même manifeste ne change rien si l’état est déjà atteint.
* **Scalable** → adapté aux grandes infrastructures (datacenters, Cloud, multi-OS).
* **Écosystème riche** → de nombreux modules prêts à l’emploi (Forge).
* **Auditabilité** → traçabilité des configurations appliquées.


</div>

---

## Définitions et historique 

### Présentation de Puppet


<div style="font-size:25px">

###  Puppet – Présentation

####  Inconvénients

* **Courbe d’apprentissage** (syntaxe spécifique en Puppet DSL).
* **Plus complexe** que des solutions agentless (ex: Ansible).
* **Dépendance au serveur maître** (sauf mode standalone).

#### Cas d’usage typiques

* Installation et configuration automatique de serveurs (Apache, Nginx, PostgreSQL, etc.).
* Gestion centralisée d’un parc de serveurs hétérogènes.
* Maintien de conformité (audit de sécurité, patching).
* Déploiement d’applications dans un environnement multi-nœuds.

</div>

---

## Définitions et historique 

### Les différentes versions et distributions Puppet


<div style="font-size:25px">

## Puppet – Histoire & Genèse

### Contexte avant Puppet

Dans les années **1990 – début 2000**, l’administration système se faisait surtout :

* À la main (connexion SSH, exécution de commandes).
* Avec des **scripts Shell/Perl** pour automatiser un peu.
* Avec des premiers outils comme **CFEngine** (1993, par Mark Burgess) → l’un des premiers logiciels de gestion de configuration déclarative.

👉 Problème : manque de standardisation, scripts difficiles à maintenir, erreurs humaines fréquentes, infrastructures de plus en plus grandes.

</div>

---

## Définitions et historique 

### Les différentes versions et distributions Puppet


<div style="font-size:25px">

## Puppet – Histoire & Genèse

#### Création de Puppet (2005)

* **Créateur : Luke Kanies**, ancien administrateur système.
* Année : **2005**.
* Société : **Reductive Labs** (rebaptisée ensuite **Puppet Labs**, puis **Puppet Inc.**).
* Objectif : fournir un outil de **gestion de configuration déclaratif, portable et reproductible**.

👉 Puppet a introduit son propre **DSL (Domain-Specific Language)** pour décrire l’état voulu d’un système.



</div>

---

## Définitions et historique 

### Les différentes versions et distributions Puppet


<div style="font-size:25px">

## Puppet – Histoire & Genèse

### Évolution chronologique

### 📌 2005 – 2010 : Premiers pas et adoption

* Puppet open source publié (Apache 2.0).
* Fonctionne en mode **maître/agent**.
* Gagne en popularité dans les **datacenters Linux/Unix**.
* Première communauté active et partage de **modules Puppet**.


</div>

---

## Définitions et historique 

### Les différentes versions et distributions Puppet


<div style="font-size:25px">

## Puppet – Histoire & Genèse

### Évolution chronologique

### 📌 2011 – 2014 : Montée en puissance

* Puppet Labs lève des fonds (série A, B, C).
* Adoption massive dans de grandes entreprises (Google, Twitter, VMware…).
* Introduction de **Puppet Forge** (dépôt de modules partagés).
* Arrivée de **PuppetDB** (base de données centralisée des faits et états).
* Puppet devient un concurrent direct de **Chef** (lancé en 2009).


</div>

---

### Définitions et historique 

#### Les différentes versions et distributions Puppet


<div style="font-size:21px">

## Puppet – Histoire & Genèse

### Évolution chronologique

### 📌 2015 – 2017 : Puppet 4.x & entreprise

* Réécriture du langage Puppet (plus structuré, typage).
* Amélioration des performances et du packaging.
* Montée en puissance de la version **Puppet Enterprise** :

  * UI Web (console).
  * RBAC (Role Based Access Control).
  * Orchestration et reporting avancé.
* Puppet entre dans le monde **DevOps** (intégrations avec CI/CD, Cloud).


</div>

---

## Définitions et historique 

### Les différentes versions et distributions Puppet


<div style="font-size:26px">

## Puppet – Histoire & Genèse

### Évolution chronologique

### 📌 2018 – 2020 : Puppet 6.x

* Stabilisation du produit.
* Support accru de Windows et Cloud.
* Arrivée de **Bolt**, outil agentless (comme Ansible) → complément utile.
* Puppet Enterprise devient la solution phare pour les grandes infrastructures.


</div>

---

## Définitions et historique 

### Les différentes versions et distributions Puppet


<div style="font-size:23px">

## Puppet – Histoire & Genèse

### Évolution chronologique

### 📌 2020 – 2023 : Puppet 7.x

* Améliorations de sécurité et compatibilité (Ruby 3, OS récents).
* Déploiements hybrides (datacenter + cloud).
* Puppet reste présent mais concurrencé fortement par :

  * **Ansible** (plus simple, agentless).
  * **Terraform** (provisionnement cloud).
  * **SaltStack** (souvent adopté par les environnements DevOps).


</div>

---

## Définitions et historique 

### Les différentes versions et distributions Puppet


<div style="font-size:25px">

## Puppet – Histoire & Genèse

### Évolution chronologique

### 📌 2023 – aujourd’hui : Puppet 8.x et Broadcom

* Puppet continue son développement (version 8.x).
* En **2022**, **Perforce Software** rachète Puppet, Inc. → continuation de son développement.
* Puppet reste utilisé dans les **grands environnements d’entreprise** (banques, télécoms, industrie).


</div>

---

## Définitions et historique 

### Les différentes versions et distributions Puppet


<div style="font-size:25px">

## Puppet – Histoire & Genèse

### Impact et héritage

* **Pionnier** de l’Infrastructure as Code (avant Terraform et Ansible).
* Premier à démocratiser le modèle **déclaratif** pour la gestion de configuration.
* A inspiré directement **Chef, Ansible et SaltStack**.
* Même si Ansible est devenu plus populaire, Puppet reste **référence historique** dans les SI complexes.


</div>

---

## Définitions et historique 

### Les différentes versions et distributions Puppet


<div style="font-size:28px">

## Puppet – Histoire & Genèse

### Ligne du temps résumée

```
1993 : CFEngine → premier outil de config auto
2005 : Création de Puppet par Luke Kanies
2011 : Puppet Labs devient connu (Puppet Forge, levées de fonds)
2015 : Puppet 4.x, essor de Puppet Enterprise
2018 : Puppet 6.x + Bolt (agentless)
2020 : Puppet 7.x, maturité
2022 : Rachat par Perforce
2023 : Puppet 8.x (nouvelle génération)
```

</div>

---

## Définitions et historique 

### Terminologie


<div style="font-size:30px">

#### Concepts de base

* **Puppet** : le moteur de gestion de configuration lui-même.
* **Infrastructure as Code (IaC)** : principe de décrire l’infrastructure dans du code plutôt que de la gérer à la main.
* **Déclaratif** : on décrit *l’état final souhaité*, Puppet décide comment y arriver.

</div>

---

## Définitions et historique 

### Terminologie


<div style="font-size:30px">

#### Architecture

* **Puppet Master (Server)** : serveur central qui contient les règles de configuration et compile les catalogues pour chaque agent.
* **Puppet Agent** : service installé sur chaque machine à configurer ; il contacte régulièrement le master pour récupérer son catalogue.
* **Node** : une machine (physique, VM, container) gérée par Puppet.

</div>

---

### Définitions et historique 

#### Terminologie


<div style="font-size:23px">

#### Langage Puppet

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

</div>

---

## Définitions et historique 

### Terminologie


<div style="font-size:22px">

#### Structuration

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

</div>

---

## Définitions et historique 

### Terminologie


<div style="font-size:30px">

### Données et inventaire

* **Facter** : outil intégré qui collecte des *facts* (informations système : OS, IP, RAM, hostname, etc.).
* **Fact** : donnée spécifique sur une machine (exemple : `osfamily=Debian`).
* **Hiera** : système hiérarchique de gestion de variables (externalisation des données de config).

</div>

---

## Définitions et historique 

### Terminologie


<div style="font-size:30px">

### Compilation et exécution

* **Catalog** : fichier compilé par le Puppet Master qui contient l’ensemble des ressources qu’un agent doit appliquer.
* **Run** : cycle d’exécution Puppet (par défaut toutes les 30 min) où l’agent vérifie sa conformité.
* **Idempotence** : exécuter plusieurs fois le même manifeste ne change rien si la machine est déjà conforme.

</div>

---

## Définitions et historique 

### Terminologie


<div style="font-size:30px">

### Outils complémentaires

* **Puppet Forge** : dépôt communautaire de modules prêts à l’emploi.
* **PuppetDB** : base de données qui stocke les facts, inventaires et rapports.
* **Bolt** : outil Puppet *agentless*, exécute des tâches ad hoc via SSH/WinRM.

</div>

---

## Définitions et historique 

### Terminologie


<div style="font-size:25px">

##  Résumé en tableau

| Terme             | Définition                                             |
| ----------------- | ------------------------------------------------------ |
| **Manifest**      | Fichier `.pp` décrivant des ressources                 |
| **site.pp**       | Point d’entrée principal des règles                    |
| **Resource**      | Élément géré (package, service, fichier, etc.)         |
| **Type**          | Catégorie de ressource (`file`, `package`, `service`…) |
| **Attribute**     | Propriété d’un type (`ensure`, `content`…)             |
| **Class**         | Regroupement de ressources réutilisables               |


</div>

---

## Définitions et historique 

### Terminologie


<div style="font-size:25px">

###  Résumé en tableau

| Terme             | Définition                                             |
| ----------------- | ------------------------------------------------------ |
| **Module**        | Paquet de manifests, fichiers et templates             |
| **Facter / Fact** | Inventaire système (OS, IP, RAM, etc.)                 |
| **Hiera**         | Gestion hiérarchique de données externes               |
| **Catalog**       | Plan compilé envoyé par le Master à l’Agent            |
| **Puppet Forge**  | Dépôt officiel de modules                              |
| **PuppetDB**      | Base de données pour inventaire et reporting           ||


</div>

---

## Définitions et historique 


<div style="font-size:25px">

<center>
<img src="./assets/arbo.png" width="450px">
</center>




</div>

---

## Définitions et historique 


<div style="font-size:25px">

<center>
<img src="./assets/arbo2.png" width="540px">
</center>




</div>

---

<!-- _class: lead -->
<!-- _paginate: false -->

## Concepts Puppet

---

## Concepts Puppet

### Le fonctionnement général de Puppet


<div style="font-size:40px">

<br>

Puppet repose sur une logique **maître / agent** (mais peut aussi tourner en standalone avec `puppet apply`).

</div>

---

### Concepts Puppet

#### Le fonctionnement général de Puppet

<div style="font-size:19px">

### 1. Définition de la configuration

* L’administrateur écrit du code Puppet (DSL) dans des **manifests** (`.pp`).
* Ces manifests décrivent **l’état souhaité** d’un système :

  * Quels **packages** doivent être installés.
  * Quels **services** doivent être démarrés.
  * Quels **fichiers** doivent exister avec tel contenu.
  * Quels **utilisateurs** doivent être présents.

👉 Exemple simple :

```puppet
package { 'nginx':
  ensure => installed,
}

service { 'nginx':
  ensure => running,
  enable => true,
}
```

</div>

---


## Concepts Puppet

### Le fonctionnement général de Puppet

<div style="font-size:25px">

### 2. Compilation côté **Puppet Master**

1. L’**agent Puppet** (installé sur chaque nœud) contacte régulièrement le **Puppet Master** (toutes les 30 minutes par défaut).
2. Le Puppet Master reçoit la requête et :

   * Identifie le nœud (hostname, certificat SSL).
   * Récupère ses **facts** (infos système via **Facter** : OS, IP, RAM, etc.).
   * Compile un **catalogue** spécifique pour ce nœud.

👉 Le **catalogue** est une version compilée des manifests adaptée à la machine.


</div>

---

## Concepts Puppet

### Le fonctionnement général de Puppet

<div style="font-size:25px">

### 3. Application côté **Puppet Agent**

1. L’agent reçoit le **catalogue**.
2. Il applique les changements nécessaires pour que la machine corresponde à l’état décrit.

   * S’il manque un package → installation.
   * Si un service est arrêté → démarrage.
   * Si un fichier n’a pas le bon contenu → mise à jour.
3. Puppet applique les changements de manière **idempotente** (aucun effet si la machine est déjà conforme).

</div>

---

## Concepts Puppet

### Le fonctionnement général de Puppet

<div style="font-size:25px">

### 4. Reporting et suivi

* Une fois l’application terminée, l’agent envoie un **rapport** au Puppet Master.
* Le rapport peut être stocké dans **PuppetDB**.
* L’administrateur peut consulter l’état de chaque machine (changement appliqué, conformité, erreurs).

</div>

---

### Concepts Puppet

#### Le fonctionnement général de Puppet

<div style="font-size:21px">

## 4. Reporting et suivi

### Modes d’exécution

* **Mode maître/agent** (classique)
  → Automatisé, vérification toutes les 30 min.
* **Mode standalone (`puppet apply`)**
  → Pas besoin de serveur Puppet, utile pour des tests ou petites infrastructures.

### Caractéristiques importantes

* **Déclaratif** → on décrit *quoi* on veut, pas *comment*.
* **Idempotent** → exécuter 10 fois le même manifeste ne change rien si l’état est déjà conforme.
* **Basé sur les facts** → chaque machine adapte sa configuration à ses caractéristiques (OS, IP, etc.).
* **Audit et traçabilité** → Puppet garde l’historique des changements appliqués.


</div>

---

### Concepts Puppet

#### Le fonctionnement général de Puppet

<div style="font-size:35px">

👉 Synthèse

1. Tu décris l’état désiré dans les manifests.
2. Le Master compile un catalogue adapté.
3. L’Agent applique et maintient la conformité.
4. Les rapports sont envoyés pour suivi et audit.


</div>

---


## Concepts Puppet

### Puppet Master – Présentation

<div style="font-size:27px">

### Définition

Le **Puppet Master** est le **serveur central** dans l’architecture **maître/agent**.
C’est lui qui contient :

* Les **manifests** (fichiers `.pp`).
* Les **modules** (ensembles réutilisables de configuration).
* Les **données Hiera**.

👉 Il compile ces éléments en **catalogues personnalisés** pour chaque machine (nœud) qui en fait la demande.

</div>

---

## Concepts Puppet

### Puppet Master – Présentation

<div style="font-size:25px">

### Fonctionnement général

1. L’**agent Puppet** sur une machine contacte le Puppet Master via SSL/TLS.
2. Le Master :

   * Authentifie le nœud avec son **certificat**.
   * Récupère les **facts** (infos système envoyées par l’agent, via **Facter**).
   * Compile les **manifests + modules + données Hiera** en un **catalogue** adapté à ce nœud.
3. Le catalogue est renvoyé à l’agent.
4. L’agent applique le catalogue et renvoie un rapport au Master.

</div>

---

## Concepts Puppet

### Puppet Master – Présentation

<div style="font-size:20px">

### Composants clés du Puppet Master

* **Puppet Server** : application principale, basée sur **JRuby + JVM**, qui compile les catalogues.
* **Manifests** (`.pp`) : déclarent les ressources (packages, services, fichiers…).
* **Modules** : organisation standardisée des manifests + templates.
* **Hiera** : gestion centralisée des variables et données (ex. mots de passe, environnements).
* **PuppetDB** : base de données optionnelle qui stocke :

  * les facts (inventaire des nœuds),
  * les catalogues,
  * les rapports.
* **Certificats SSL (CA Puppet)** : le Master agit souvent comme autorité de certification interne pour sécuriser les communications.

</div>

---

## Concepts Puppet

### Puppet Master – Présentation

<div style="font-size:27px">

### Gestion multi-environnements

<br>

Un Puppet Master peut gérer plusieurs environnements en parallèle :

* **production/** : manifests stables pour la prod.
* **staging/** : tests avant mise en production.
* **development/** : pour les développeurs/ops.

👉 Chaque environnement a son propre `site.pp`, modules et variables Hiera.

</div>

---


## Concepts Puppet

### Puppet Master – Présentation

<div style="font-size:35px">

#### Alternatives au Puppet Master

* **Puppet apply** : exécution locale, pas besoin de Master → pratique pour petites infrastructures.
* **Puppet Bolt** : exécution *agentless* (sans Master ni Agent).
* **Puppet Enterprise Console** : interface graphique pour gérer le Master et ses nœuds.

</div>

---

## Concepts Puppet

### Puppet Master – Présentation

<div style="font-size:25px">

#### Exemple simple côté Puppet Master

Imaginons que ton **`site.pp`** sur le Puppet Master contienne :

```puppet
node 'web01.example.com' {
  package { 'apache2':
    ensure => installed,
  }

  service { 'apache2':
    ensure => running,
    enable => true,
  }
}
```
</div>

---

## Concepts Puppet

### Puppet Master – Présentation

<div style="font-size:30px">

### Exemple simple côté Puppet Master

👉 Quand `web01.example.com` contacte le Master :

1. Le Master compile ce manifeste.
2. Envoie un **catalogue** disant : *Apache doit être installé et démarré*.
3. L’agent applique et démarre Apache si nécessaire.

</div>

---

## Concepts Puppet

### Puppet Master – Présentation

<div style="font-size:23px">

### Avantages d’un Puppet Master

* Gestion **centralisée** de la configuration.
* **Scalable** : peut gérer des centaines ou milliers de nœuds.
* Sécurisé (SSL).
* Compatible multi-OS (Linux, Windows, Solaris…).

### Inconvénients

* **Plus complexe** à installer (par rapport à Ansible ou Puppet apply).
* Dépendance au Master (si le serveur tombe, les agents ne peuvent plus récupérer de nouveaux catalogues).
* Consommation de ressources (car basé sur la JVM).

</div>

---

## Concepts Puppet

### Puppet Master – Présentation

<div style="font-size:40px">

<br>

👉 En résumé : le **Puppet Master est le cerveau de Puppet** : il compile les règles et fournit des catalogues adaptés à chaque nœud.

</div>

---

## Concepts Puppet

### Puppet Agent – Présentation

<div style="font-size:30px">


### Définition

Le **Puppet Agent** est un service installé sur chaque machine (appelée *nœud*) que l’on veut gérer avec Puppet.

* Il s’exécute en arrière-plan (daemon/service).
* Il contacte régulièrement le **Puppet Master** (par défaut toutes les 30 minutes).
* Il applique le **catalogue** généré par le Master sur la machine locale.
* Il remonte un **rapport** vers le Master (ou PuppetDB).

</div>

---

## Concepts Puppet

### Puppet Agent – Présentation

<div style="font-size:27px">


### Cycle de fonctionnement de l’Agent

1. **Connexion sécurisée au Master**

   * L’agent établit une connexion TLS avec le Puppet Master.
   * Authentification via certificats (gérés par le CA Puppet).

2. **Envoi des Facts**

   * L’agent envoie les **facts** collectés via **Facter** :

     * OS, version, adresse IP, RAM, CPU, hostname, etc.

</div>

---

## Concepts Puppet

### Puppet Agent – Présentation

<div style="font-size:27px">

### Cycle de fonctionnement de l’Agent

3. **Réception du catalogue**

   * Le Master compile un **catalogue** spécifique pour ce nœud en fonction :

     * des manifests,
     * des modules,
     * des variables Hiera,
     * et des facts envoyés.
   * L’agent télécharge le catalogue.


</div>

---

### Concepts Puppet

#### Puppet Agent – Présentation

<div style="font-size:20px">

### Cycle de fonctionnement de l’Agent

4. **Application du catalogue**

   * L’agent applique localement les instructions :

     * Installe ou supprime des packages.
     * Démarre/arrête des services.
     * Crée/modifie des fichiers.
     * Ajoute des utilisateurs/groupes.

5. **Rapport**

   * L’agent renvoie un rapport d’état :

     * Changements effectués.
     * Ressources déjà conformes.
     * Erreurs éventuelles.


</div>

---

## Concepts Puppet

### Puppet Agent – Présentation

<div style="font-size:27px">

### Modes d’exécution

* **Daemon (service)** : mode classique, l’agent tourne en arrière-plan et s’exécute toutes les 30 min.
* **Exécution manuelle** :

  ```bash
  puppet agent -t
  ```

  👉 Lance immédiatement une exécution ("test run").
* **Mode standalone (sans Master)** : avec `puppet apply`, l’agent exécute directement un manifeste local.

</div>

---

## Concepts Puppet

### Puppet Agent – Présentation

<div style="font-size:30px">

### Fichiers et répertoires importants côté Agent

* `/etc/puppetlabs/puppet/puppet.conf` : fichier de configuration de l’agent.
* `/var/lib/puppet/ssl/` : certificats SSL de l’agent.
* `/var/log/puppetlabs/puppet/puppet.log` : logs des exécutions.
* `/etc/puppetlabs/code/environments/` : environnement local (en mode `puppet apply`).

</div>

---

### Concepts Puppet

#### Puppet Agent – Présentation

<div style="font-size:22px">

### Exemple d’exécution Puppet Agent

Sur une machine gérée :

```bash
sudo puppet agent -t
```

👉 Exemple de sortie :

```
Info: Caching catalog for web01.example.com
Info: Applying configuration version '1694610847'
Notice: /Stage[main]/Apache/Package[apache2]/ensure: created
Notice: /Stage[main]/Apache/Service[apache2]/ensure: ensure changed 'stopped' to 'running'
Notice: Applied catalog in 5.37 seconds
```

➡ Ici :

* Puppet a installé Apache2.
* Il a démarré le service.
* Il confirme que le catalogue est appliqué.

</div>

---

### Concepts Puppet

#### Puppet Agent – Présentation

<div style="font-size:25px">

### Avantages du Puppet Agent

* **Autonomie** : applique la configuration localement.
* **Sécurité** : communication SSL avec le Master.
* **Idempotence** : aucun changement si la machine est déjà conforme.
* **Inventaire** : fournit automatiquement ses caractéristiques (facts).

### Inconvénients

* **Installation obligatoire** sur chaque nœud (contrairement à Ansible agentless).
* Dépendance au Master pour recevoir un catalogue (sauf mode standalone).
* Complexité supplémentaire (gestion des certificats, logs, etc.).


</div>

---

### Concepts Puppet

#### Puppet Agent – Présentation

<div style="font-size:35px">

#### Résumé du rôle du Puppet Agent

<br>

* Il **demande** la configuration au Master.
* Il **applique** le catalogue reçu localement.
* Il **rapporte** l’état de la machine.

<br>

👉 En clair : le **Puppet Master décide**, le **Puppet Agent exécute** ✅


</div>

---

### Concepts Puppet

#### Principaux types de ressources Puppet

<div style="font-size:30px">
<br>

Une **ressource** = un élément du système que Puppet sait gérer (paquet, fichier, service, utilisateur, etc.).

Une **ressource** est l’**unité de base** dans Puppet.
C’est la **plus petite description** d’un élément que Puppet doit gérer sur un système.

* Chaque ressource décrit **l’état souhaité** (par ex. « le paquet nginx doit être installé »).
* Puppet s’assure que le système **atteint et garde cet état** (idempotence).

</div>

---


### Concepts Puppet

#### Principaux types de ressources Puppet

<div style="font-size:28px">


#### Caractéristiques d’une ressource

1. **Type** → ce que Puppet gère

   * Exemples : `package`, `service`, `file`, `user`, `cron`, `exec`…

2. **Title** → l’identifiant de la ressource (souvent le nom ou chemin)

   * Ex. `"nginx"`, `"/etc/motd"`, `"sshd"`

3. **Attributes** → les propriétés que Puppet doit appliquer

   * Ex. `ensure => installed`, `enable => true`, `mode => '0644'`

</div>

---

### Concepts Puppet

#### Principaux types de ressources Puppet

<div style="font-size:25px">

#### 1️⃣ **Package**

👉 Installe, met à jour ou supprime un paquet logiciel.

```puppet
package { 'nginx':
  ensure => installed,   # ou absent, latest, 1.18.0, etc.
}
```

#### 2️⃣ **Service**

👉 Démarre, arrête ou active un service système.

```puppet
service { 'nginx':
  ensure => running,
  enable => true,
}
```
</div>

---

### Concepts Puppet

#### Principaux types de ressources Puppet

<div style="font-size:28px">

#### 3️⃣ **File**

👉 Gère les fichiers et répertoires (contenu, permissions, propriétaire).

```puppet
file { '/etc/motd':
  ensure  => file,
  content => "Bienvenue sur ce serveur géré par Puppet !\n",
  owner   => 'root',
  group   => 'root',
  mode    => '0644',
}
```


</div>

---

### Concepts Puppet

#### Principaux types de ressources Puppet

<div style="font-size:25px">

#### 4️⃣ **User / Group**

👉 Crée ou supprime des utilisateurs et groupes.

```puppet
user { 'mohamed':
  ensure     => present,
  uid        => 1001,
  home       => '/home/mohamed',
  shell      => '/bin/bash',
  managehome => true,
}
```

```puppet
group { 'developers':
  ensure => present,
  gid    => 2001,
}
```


</div>

---

### Concepts Puppet

#### Principaux types de ressources Puppet

<div style="font-size:24px">

#### 5️⃣ **Exec**

👉 Exécute une commande (⚠️ à utiliser avec précaution, car non idempotent par défaut).

```puppet
exec { 'update_packages':
  command => '/usr/bin/apt-get update',
  path    => ['/usr/bin', '/bin'],
}
```

#### 6️⃣ **Cron**

👉 Gère des tâches planifiées cron.

```puppet
cron { 'backup':
  command => '/usr/local/bin/backup.sh',
  user    => 'root',
  hour    => '2',
  minute  => '0',
}
```


</div>

---

### Concepts Puppet

#### Principaux types de ressources Puppet

<div style="font-size:23px">

#### 7️⃣ **Mount**

👉 Déclare et monte un système de fichiers.

```puppet
mount { '/mnt/data':
  ensure  => mounted,
  atboot  => true,
  device  => '/dev/sdb1',
  fstype  => 'ext4',
  options => 'defaults',
}
```

#### 8️⃣ **Host**

👉 Gère le fichier `/etc/hosts`.

```puppet
host { 'puppetagent1.localdomain':
  ensure => present,
  ip     => '192.168.56.11',
}
```

</div>

---

### Concepts Puppet

#### Principaux types de ressources Puppet

<div style="font-size:22px">

#### 9️⃣ **Firewall** (via module)

👉 Règles iptables/firewalld.

```puppet
firewall { '100 allow ssh':
  proto  => tcp,
  dport  => 22,
  action => accept,
}
```

#### 🔟 **Resource abstraites via modules Forge**

👉 Puppet Forge fournit plein d’autres types :

* `docker::image`, `docker::container` (gestion Docker)
* `mysql::db`, `postgresql::server` (bases de données)
* `apache::vhost` (Apache)
* `kubernetes::pod`, etc.


</div>

---

## Concepts Puppet

### La notion de Facter

<div style="font-size:28px">

<br>

**Facter** est un outil intégré à Puppet qui sert à **collecter des informations système** (*facts*) sur chaque nœud.

* C’est une **commande en ligne** (`facter`) et une **librairie** utilisée par Puppet.
* Il fournit des **valeurs clés** (OS, adresse IP, RAM, CPU, etc.) que Puppet peut utiliser dans ses manifests et catalogues.

👉 Exemple :

* `os.name = Ubuntu`
* `ipaddress = 192.168.1.10`
* `memory.total = 8 GB`

</div>

---

## Concepts Puppet

### La notion de Facter

<div style="font-size:27px">

### Rôle dans Puppet

<br>

Lorsqu’un **Puppet Agent** contacte le **Puppet Master** :

1. L’agent exécute **Facter** localement.
2. Les *facts* collectés sont envoyés au Master.
3. Le Master compile un **catalogue personnalisé** pour ce nœud en fonction de ses caractéristiques.

👉 Cela permet d’avoir des configurations **dynamiques et adaptées** à chaque machine.

</div>

---

## Concepts Puppet

### La notion de Facter

<div style="font-size:25px">

### Types de facts

1. **Facts intégrés (built-in facts)**

   * Déjà inclus par défaut dans Facter.
   * Exemples :

     * `os.name` → type d’OS (Ubuntu, CentOS, Windows).
     * `ipaddress` → adresse IP principale.
     * `hostname` → nom d’hôte.
     * `processors.count` → nombre de CPU.

</div>

---

## Concepts Puppet

### La notion de Facter

<div style="font-size:25px">

### Types de facts

2. **Facts personnalisés (custom facts)**

   * Ajoutés par l’admin dans `/etc/puppetlabs/facter/facts.d/`.
   * Exemple :

     ```ruby
     Facter.add('role') do
       setcode do
         'webserver'
       end
     end
     ```

     👉 Ajoute un fact `role=webserver`.
</div>

---

## Concepts Puppet

### La notion de Facter

<div style="font-size:27px">

### Types de facts

3. **External facts (facts externes)**

   * Scripts simples (bash, Python, texte) placés dans `facts.d/`.
   * Exemple : fichier `/etc/puppetlabs/facter/facts.d/environment.txt` :

     ```
     environment=production
     ```

</div>

---

### Concepts Puppet

#### La notion de Facter

<div style="font-size:21px">


### Commandes utiles

* Lister tous les facts d’une machine :

  ```bash
  facter
  ```
* Filtrer un fact particulier :

  ```bash
  facter os
  facter ipaddress
  facter processors.count
  ```
* Format JSON (utile pour API) :

  ```bash
  facter -j
  ```
* Format YAML :

  ```bash
  facter -y
  ```


</div>

---


### Concepts Puppet

#### La notion de Facter

<div style="font-size:27px">


#### Exemple d’utilisation dans Puppet

Manifeste Puppet qui configure Apache **seulement sur Debian/Ubuntu** :

```puppet
if $facts['os']['family'] == 'Debian' {
  package { 'apache2':
    ensure => installed,
  }
} else {
  package { 'httpd':
    ensure => installed,
  }
}
```

👉 Ici, Puppet installe **apache2** sur Debian/Ubuntu et **httpd** sur RedHat/CentOS, grâce aux *facts*.


</div>

---

## Concepts Puppet

### La notion de Facter

<div style="font-size:30px">

<br>

### Avantages de Facter

* **Automatisation intelligente** → permet d’adapter la config selon le système.
* **Extensible** → custom & external facts.
* **Interopérable** → fonctionne sur Linux, Windows, MacOS, Solaris…
* **Intégré** à Puppet (utilisé à chaque run).

</div>

---

## Concepts Puppet

### La notion de Facter

<div style="font-size:30px">

###  Résumé

* **Facter = inventaire automatique** des machines.
* Il fournit des **facts** (OS, IP, mémoire, CPU, etc.).
* Ces facts sont utilisés pour **adapter la configuration** envoyée par le Puppet Master.
* Tu peux créer tes **facts personnalisés** pour enrichir l’inventaire.

</div>

---


<!-- _class: lead -->
<!-- _paginate: false -->

## Utiliser Puppet

---

## Utiliser Puppet

### Le code déclaratif et impératif

<div style="font-size:25px">

### 1. Approche impérative

👉 **On décrit les actions à exécuter, dans l’ordre exact.**

* C’est comme un **script shell** : on dit à la machine **comment** faire.
* Exemple Bash :

  ```bash
  apt-get update
  apt-get install -y apache2
  systemctl enable apache2
  systemctl start apache2
  echo "Hello world" > /var/www/html/index.html
  ```

➡ Ici, on **décrit la procédure** étape par étape.

</div>

---

### Utiliser Puppet

#### Le code déclaratif et impératif

<div style="font-size:20px">

### 2. Approche déclarative (Puppet)

👉 **On décrit l’état final souhaité, sans dire comment y arriver.**

* Puppet se charge de faire les actions nécessaires pour atteindre cet état.
* Exemple Puppet :

  ```puppet
  package { 'apache2':
    ensure => installed,
  }

  service { 'apache2':
    ensure => running,
    enable => true,
  }

  file { '/var/www/html/index.html':
    ensure  => file,
    content => "Hello world\n",
  }
  ```

</div>

---

### Utiliser Puppet

#### Le code déclaratif et impératif

<div style="font-size:25px">

### 2. Approche déclarative (Puppet)

<br>

➡ Ici, on dit seulement :

* *Apache doit être installé*
* *Le service Apache doit être démarré et activé au boot*
* *Un fichier index.html doit contenir ce texte*

👉 Puppet décide :

* S’il faut installer Apache (ou pas si déjà installé).
* S’il faut démarrer Apache (ou pas si déjà démarré).
* S’il faut créer/mettre à jour `index.html`.

</div>

---

## Utiliser Puppet

### Le code déclaratif et impératif

<div style="font-size:25px">

## Comparaison

| Caractéristique       | Impératif                                                 | Déclaratif                                                        |
| --------------------- | --------------------------------------------------------- | ----------------------------------------------------------------- |
| **Description**       | Comment faire (procédure)                                 | Quoi obtenir (résultat)                                           |
| **Ordre d’exécution** | Critique (les étapes doivent suivre un ordre exact)       | Pas critique (Puppet calcule l’ordre en fonction des dépendances) |
| **Idempotence**       | Pas garanti (relancer peut réinstaller, écraser, planter) | Garanti (si l’état est déjà atteint, rien ne change)              |
| **Exemple**           | Script Bash, Chef en mode recette                         | Puppet, Terraform, Ansible (playbooks YAML)                       |


</div>

---

## Utiliser Puppet

### Le code déclaratif et impératif

<div style="font-size:25px">

### Dans Puppet : du déclaratif… mais aussi un peu d’impératif
 <br>

Même si Puppet est **déclaratif par nature**, on peut introduire de l’**impératif** :

### Exemple 1 – Déclaratif classique

```puppet
package { 'nginx':
  ensure => installed,
}
```

➡ Nginx doit être installé, Puppet s’en occupe.

</div>

---

### Utiliser Puppet

#### Le code déclaratif et impératif

<div style="font-size:25px">

<br>

### Exemple 2 – Déclaratif + dépendance (ordering implicite)

```puppet
file { '/etc/nginx/nginx.conf':
  ensure  => file,
  source  => 'puppet:///modules/nginx/nginx.conf',
  require => Package['nginx'],
}
```

➡ Ici, Puppet sait qu’il doit d’abord installer `nginx` **avant** de gérer le fichier.

</div>

---

## Utiliser Puppet

### Le code déclaratif et impératif

<div style="font-size:25px">

### Exemple 3 – Impératif (exec)

```puppet
exec { 'update-packages':
  command => '/usr/bin/apt-get update',
}

exec { 'install-nginx':
  command => '/usr/bin/apt-get install -y nginx',
  require => Exec['update-packages'],
}
```

➡ Ici, on dit **quelle commande exécuter et dans quel ordre** → impératif.
C’est utile pour des cas particuliers (scripts, migration de données), mais pas recommandé comme pratique standard.

</div>

---

## Utiliser Puppet

### Le code déclaratif et impératif

<div style="font-size:25px">

### Résumé

* Puppet est **avant tout déclaratif** ✅ : tu décris *l’état final*.
* Le moteur Puppet calcule *comment y arriver* (installation, démarrage, création de fichiers).
* Mais Puppet permet aussi d’être **impératif** (via `exec`), quand on doit exécuter des commandes précises.
* 👉 Bonnes pratiques : utiliser le déclaratif (idempotence, lisibilité) et réserver l’impératif aux cas spéciaux.
</div>

---

## Utiliser Puppet

### L'idempotence

<div style="font-size:30px">

#### Définition générale

👉 Une opération est **idempotente** si, lorsqu’on l’exécute plusieurs fois, **le résultat final est toujours le même**.

* **En mathématiques** : `f(f(x)) = f(x)`
* **En informatique** : répéter la même commande ou le même script ne change pas l’état si celui-ci est déjà conforme.

</div>

---

## Utiliser Puppet

### L'idempotence

<div style="font-size:30px">

#### Idempotence dans Puppet

<br>

Puppet est conçu pour être **idempotent** :

* Tu décris l’**état final souhaité** (ex. *Apache installé et démarré*).
* Puppet applique les changements uniquement si nécessaire.
* Si l’état est déjà atteint, Puppet **ne fait rien**.

</div>

---

### Utiliser Puppet

#### L'idempotence

<div style="font-size:20px">

### Exemple 1 – Déclaratif et idempotent

```puppet
package { 'nginx':
  ensure => installed,
}

service { 'nginx':
  ensure => running,
  enable => true,
}
```

➡ Premier run :

* Puppet installe **nginx**.
* Démarre le service.
* Active nginx au boot.

➡ Deuxième run :

* Puppet vérifie.
* Rien n’a changé → **aucune action exécutée**.

</div>

---

## Utiliser Puppet

### L'idempotence

<div style="font-size:30px">

#### Exemple 2 – Non idempotent (impératif avec `exec`)

```puppet
exec { 'install-nginx':
  command => '/usr/bin/apt-get install -y nginx',
}
```

➡ Premier run : nginx est installé.
➡ Deuxième run : Puppet relance `apt-get install` inutilement → pas idempotent.

</div>

---

## Utiliser Puppet

### L'idempotence

<div style="font-size:28px">

### Avantages de l’idempotence

* **Sécurité** : éviter les actions répétées dangereuses (réinstallation, écrasement de fichiers).
* **Prévisibilité** : un run Puppet n’a d’effet que si nécessaire.
* **Auditabilité** : Puppet indique si une ressource est déjà conforme ou si elle a changé.
* **Automatisation continue** : l’agent peut s’exécuter toutes les 30 minutes sans risque de détruire l’existant.

</div>

---

## Utiliser Puppet

### L'idempotence

<div style="font-size:30px">

### Résumé

* **Idempotence = état final stable** : plusieurs exécutions donnent le même résultat.
* Puppet est **idempotent par nature** grâce à son langage déclaratif.
* **`exec`** et les approches impératives cassent l’idempotence → à utiliser avec précaution.

</div>

---

## Utiliser Puppet

### La notion d'état et sans état

<div style="font-size:25px">

### 1. Généralités : état vs sans état

### **Avec état (stateful)**

* Le système **mémorise et maintient un état**.
* Chaque exécution dépend de ce qui a déjà été fait.
* On peut vérifier si le résultat est conforme et corriger si nécessaire.

👉 Exemple :

* Une base de données **MySQL** garde un état (les données stockées).
* Puppet sait si *Apache est installé et démarré*, il ne le réinstalle pas inutilement.

</div>

---

## Utiliser Puppet

### La notion d'état et sans état

<div style="font-size:25px">

### 1. Généralités : état vs sans état

### ❌ **Sans état (stateless)**

* Le système **n’a pas de mémoire du passé**.
* Chaque exécution est indépendante.
* Pas de suivi, pas de garantie de conformité continue.

👉 Exemple :

* Un **serveur web stateless** : il ne garde aucune session utilisateur, chaque requête est indépendante.
* Un **script Shell** qui réinstalle Apache à chaque exécution (sans vérifier s’il est déjà installé).

</div>

---


## Utiliser Puppet

### La notion d'état et sans état

<div style="font-size:20px">

### 2. Dans Puppet

Puppet repose sur la **gestion d’état (stateful)** :

* Tu définis l’**état final souhaité** dans un manifeste.
* Puppet vérifie à chaque exécution si cet état est déjà atteint.
* Si oui → il ne fait rien (**idempotence**).
* Si non → il applique les changements nécessaires.

👉 Exemple déclaratif (avec état) :

```puppet
package { 'nginx':
  ensure => installed,
}
```

➡ Puppet regarde si `nginx` est installé :

* Si installé → rien à faire.
* Si absent → Puppet l’installe.


</div>

---

## Utiliser Puppet

### La notion d'état et sans état

<div style="font-size:28px">

### 2. Dans Puppet

👉 Exemple sans état (impératif) avec `exec` :

```puppet
exec { 'install-nginx':
  command => '/usr/bin/apt-get install -y nginx',
}
```

➡ À chaque run, Puppet relance `apt-get install`, **même si nginx est déjà présent**.

* Pas de notion d’état.
* Pas d’idempotence.


</div>

---

## Utiliser Puppet

### La notion d'état et sans état

<div style="font-size:28px">

### 3. Comparaison visuelle

| Approche      | Exemple                                                           | État ? | Idempotence ? |
| ------------- | ----------------------------------------------------------------- | ------ | ------------- |
| **Avec état** | `package { 'nginx': ensure => installed }`                        | Oui    | Oui           |
| **Sans état** | `exec { 'install-nginx': command => 'apt-get install -y nginx' }` | Non    | Non           |

</div>

---

## Utiliser Puppet

### La notion d'état et sans état

<div style="font-size:24px">

### 4. Avantages et inconvénients

#### Avec état

✔️ Cohérence garantie
✔️ Idempotence
✔️ Audit possible (rapport Puppet)
❌ Plus complexe à mettre en place

#### Sans état

✔️ Simple, rapide
✔️ Pas besoin d’inventaire
❌ Pas de garantie (chaque exécution refait tout)
❌ Risque de redondance et d’erreurs

</div>

---

## Utiliser Puppet

### La notion d'état et sans état

<div style="font-size:30px">

### Résumé

* **Avec état (stateful)** : Puppet vérifie et maintient un état → c’est le mode normal.
* **Sans état (stateless)** : on exécute des actions sans se soucier du résultat → c’est ce qu’on obtient quand on utilise Puppet de façon impérative (`exec`).

</div>

---

### Utiliser Puppet

####  Le principe de codage

<div style="font-size:20px">

### 1. KISS (*Keep It Simple, Stupid*)

* Écrire des manifestes clairs et lisibles.
* Éviter la complexité inutile.
* Exemple :

  ```puppet
  # Mauvais : inutilement complexe
  if $::osfamily == 'RedHat' or $::osfamily == 'Debian' {
    package { 'ntp':
      ensure => installed,
    }
  }

  # Bon : plus simple
  package { 'ntp':
    ensure => installed,
  }
  ```

  👉 Puppet se charge de résoudre la plateforme (grâce aux modules officiels).

</div>

---

### Utiliser Puppet

####  Le principe de codage

<div style="font-size:20px">

#### 2. DRY (*Don’t Repeat Yourself*)

* Factoriser le code pour éviter les répétitions.
* Utiliser **classes**, **définitions** ou **Hiera**.
* Exemple :

  ```puppet
  # Mauvais : duplication
  package { 'nginx':
    ensure => installed,
  }
  service { 'nginx':
    ensure => running,
    enable => true,
  }
  # Bon : classe réutilisable
  class nginx {
    package { 'nginx': ensure => installed }
    service { 'nginx': ensure => running, enable => true }
  }
  include nginx
  ```

</div>

---

### Utiliser Puppet

####  Le principe de codage

<div style="font-size:20px">

### Conditions (`if`, `case`, `unless`)

#### If / Else

```puppet
if $facts['os']['family'] == 'RedHat' {
  package { 'httpd': ensure => installed }
} else {
  package { 'apache2': ensure => installed }
}
```
#### Case

```puppet
case $facts['os']['family'] {
  'RedHat': { $web_package = 'httpd' }
  'Debian': { $web_package = 'apache2' }
  default:  { $web_package = 'nginx' }
}

package { $web_package: ensure => installed }
```

</div>

---

## Utiliser Puppet

###  Le principe de codage

<div style="font-size:27px">

### Conditions (`if`, `case`, `unless`)

#### Unless

```puppet
unless $facts['os']['family'] == 'Debian' {
  notify { 'Ce n’est pas une machine Debian !': }
}
```
</div>

---

### Utiliser Puppet

####  Le principe de codage

<div style="font-size:20px">

#### Itérations

Il n’y a pas de boucle classique comme en bash ou python, mais on utilise **resources collector**, **each** ou **create\_resources**.

#### Exemple avec `each`

```puppet
$packages = ['git', 'curl', 'vim']

$packages.each |$pkg| {
  package { $pkg: ensure => installed }
}
```

#### Exemple avec `create_resources`

```puppet
$users = {
  'alice' => { ensure => present, uid => 1001 },
  'bob'   => { ensure => present, uid => 1002 },
}

create_resources(user, $users)
```
</div>

---

### Utiliser Puppet

####  Le principe de codage

<div style="font-size:20px">

#### Itérations

Il n’y a pas de boucle classique comme en bash ou python, mais on utilise **resources collector**, **each** ou **create\_resources**.

#### Exemple avec `each`

```puppet
$packages = ['git', 'curl', 'vim']

$packages.each |$pkg| {
  package { $pkg: ensure => installed }
}
```

#### Exemple avec `create_resources`

```puppet
$users = {
  'alice' => { ensure => present, uid => 1001 },
  'bob'   => { ensure => present, uid => 1002 },
}

create_resources(user, $users)
```
</div>

---

### Utiliser Puppet

####  Les environnements

<div style="font-size:19px">

#### Qu’est-ce qu’un environnement Puppet ?

* Un **environnement** est un **espace logique et physique** qui contient du code Puppet (manifestes, modules, données).
* Chaque agent Puppet est associé à un environnement.
* On peut ainsi avoir :

  * **production** : stable, utilisé par les serveurs en prod.
  * **development** : pour tester du nouveau code.
  * **testing** : pour valider avant déploiement.

👉 Cela permet d’appliquer **des configurations différentes** aux machines selon leur rôle, sans mélanger les codes.

#### Exemple avec `create_resources`

```puppet
$users = {
  'alice' => { ensure => present, uid => 1001 },
  'bob'   => { ensure => present, uid => 1002 },
}

create_resources(user, $users)
```
</div>

---

### Utiliser Puppet

####  Les environnements

<div style="font-size:19px">

### Arborescence des environnements

Par défaut, sur le Puppet Master, les environnements sont sous :

```bash
/etc/puppetlabs/code/environments/
```

Exemple d’arborescence :

```bash
/etc/puppetlabs/code/environments/
├── production
│   ├── manifests
│   │   └── site.pp
│   └── modules
│       ├── nginx
│       └── mysql
└── development
    ├── manifests
    │   └── site.pp
    └── modules
        └── testmodule
```

* **manifests/** : contient les fichiers `.pp` (ex. `site.pp`).
* **modules/** : contient les modules Puppet (réutilisables).

</div>

---

### Utiliser Puppet

####  Les environnements

<div style="font-size:21px">

### Configuration des environnements

Fichier principal :

```ini
/etc/puppetlabs/puppet/puppet.conf
```

Exemple :

```ini
[main]
certname = puppetmaster.example.com
server   = puppetmaster.example.com

[production]
manifest = /etc/puppetlabs/code/environments/production/manifests
modulepath = /etc/puppetlabs/code/environments/production/modules

[development]
manifest = /etc/puppetlabs/code/environments/development/manifests
modulepath = /etc/puppetlabs/code/environments/development/modules
```

</div>










