Excellent 👍 tu veux maintenant le **détail sur le Puppet Agent**.
C’est la pièce complémentaire au **Puppet Master** : si le Master est le cerveau 🧠, l’Agent est le bras 🖐️ qui applique la configuration.

---

# 🤖 Puppet Agent – Présentation

## 🔹 Définition

Le **Puppet Agent** est un service installé sur chaque machine (appelée *nœud*) que l’on veut gérer avec Puppet.

* Il s’exécute en arrière-plan (daemon/service).
* Il contacte régulièrement le **Puppet Master** (par défaut toutes les 30 minutes).
* Il applique le **catalogue** généré par le Master sur la machine locale.
* Il remonte un **rapport** vers le Master (ou PuppetDB).

---

## 🔹 Cycle de fonctionnement de l’Agent

1. **Connexion sécurisée au Master**

   * L’agent établit une connexion TLS avec le Puppet Master.
   * Authentification via certificats (gérés par le CA Puppet).

2. **Envoi des Facts**

   * L’agent envoie les **facts** collectés via **Facter** :

     * OS, version, adresse IP, RAM, CPU, hostname, etc.

3. **Réception du catalogue**

   * Le Master compile un **catalogue** spécifique pour ce nœud en fonction :

     * des manifests,
     * des modules,
     * des variables Hiera,
     * et des facts envoyés.
   * L’agent télécharge le catalogue.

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

---

## 🔹 Modes d’exécution

* **Daemon (service)** : mode classique, l’agent tourne en arrière-plan et s’exécute toutes les 30 min.
* **Exécution manuelle** :

  ```bash
  puppet agent -t
  ```

  👉 Lance immédiatement une exécution ("test run").
* **Mode standalone (sans Master)** : avec `puppet apply`, l’agent exécute directement un manifeste local.

---

## 🔹 Fichiers et répertoires importants côté Agent

* `/etc/puppetlabs/puppet/puppet.conf` : fichier de configuration de l’agent.
* `/var/lib/puppet/ssl/` : certificats SSL de l’agent.
* `/var/log/puppetlabs/puppet/puppet.log` : logs des exécutions.
* `/etc/puppetlabs/code/environments/` : environnement local (en mode `puppet apply`).

---

## 🔹 Exemple d’exécution Puppet Agent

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

---

## 🔹 Avantages du Puppet Agent

* **Autonomie** : applique la configuration localement.
* **Sécurité** : communication SSL avec le Master.
* **Idempotence** : aucun changement si la machine est déjà conforme.
* **Inventaire** : fournit automatiquement ses caractéristiques (facts).

## 🔹 Inconvénients

* **Installation obligatoire** sur chaque nœud (contrairement à Ansible agentless).
* Dépendance au Master pour recevoir un catalogue (sauf mode standalone).
* Complexité supplémentaire (gestion des certificats, logs, etc.).

---

## 🔹 Résumé du rôle du Puppet Agent

* Il **demande** la configuration au Master.
* Il **applique** le catalogue reçu localement.
* Il **rapporte** l’état de la machine.

👉 En clair : le **Puppet Master décide**, le **Puppet Agent exécute** ✅.

---

Veux-tu que je prépare un **schéma visuel simple Master ↔ Agent** (flux de facts, catalogue, rapport) pour bien visualiser le cycle complet ?
