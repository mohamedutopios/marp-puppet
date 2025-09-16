Parfait 👌 tu veux comprendre **Facter**, qui est une brique essentielle de Puppet.
Allons-y en détail, avec explications, exemples et cas concrets.

---

# 🧩 Facter – Définition

**Facter** est un outil intégré à Puppet qui sert à **collecter des informations système** (*facts*) sur chaque nœud.

* C’est une **commande en ligne** (`facter`) et une **librairie** utilisée par Puppet.
* Il fournit des **valeurs clés** (OS, adresse IP, RAM, CPU, etc.) que Puppet peut utiliser dans ses manifests et catalogues.

👉 Exemple :

* `os.name = Ubuntu`
* `ipaddress = 192.168.1.10`
* `memory.total = 8 GB`

---

# 🔹 Rôle dans Puppet

Lorsqu’un **Puppet Agent** contacte le **Puppet Master** :

1. L’agent exécute **Facter** localement.
2. Les *facts* collectés sont envoyés au Master.
3. Le Master compile un **catalogue personnalisé** pour ce nœud en fonction de ses caractéristiques.

👉 Cela permet d’avoir des configurations **dynamiques et adaptées** à chaque machine.

---

# 🔹 Types de facts

1. **Facts intégrés (built-in facts)**

   * Déjà inclus par défaut dans Facter.
   * Exemples :

     * `os.name` → type d’OS (Ubuntu, CentOS, Windows).
     * `ipaddress` → adresse IP principale.
     * `hostname` → nom d’hôte.
     * `processors.count` → nombre de CPU.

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

3. **External facts (facts externes)**

   * Scripts simples (bash, Python, texte) placés dans `facts.d/`.
   * Exemple : fichier `/etc/puppetlabs/facter/facts.d/environment.txt` :

     ```
     environment=production
     ```

---

# 🔹 Commandes utiles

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

---

# 🔹 Exemple d’utilisation dans Puppet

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

---

# 🔹 Avantages de Facter

* **Automatisation intelligente** → permet d’adapter la config selon le système.
* **Extensible** → custom & external facts.
* **Interopérable** → fonctionne sur Linux, Windows, MacOS, Solaris…
* **Intégré** à Puppet (utilisé à chaque run).

---

# 🔄 Résumé

* **Facter = inventaire automatique** des machines.
* Il fournit des **facts** (OS, IP, mémoire, CPU, etc.).
* Ces facts sont utilisés pour **adapter la configuration** envoyée par le Puppet Master.
* Tu peux créer tes **facts personnalisés** pour enrichir l’inventaire.

---

👉 Veux-tu que je te prépare une **démonstration pratique pas à pas** (exécution de `facter`, ajout d’un fact personnalisé, et utilisation dans un manifeste Puppet) comme si tu étais sur un vrai serveur ?
