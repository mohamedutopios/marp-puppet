Très bon réflexe 👌, après avoir vu **modules**, il faut parler de **Puppet Forge**, qui est l’endroit où la majorité des administrateurs et formateurs vont chercher des modules prêts à l’emploi.

---

# 🔹 Définition

**Puppet Forge** est le **dépôt officiel de modules Puppet**.
C’est une **marketplace** gratuite ([https://forge.puppet.com](https://forge.puppet.com)) où l’on peut :

* Télécharger des modules communautaires ou officiels.
* Publier ses propres modules.
* Consulter la documentation et les exemples d’utilisation.

👉 C’est un peu comme **Docker Hub pour Docker** ou **npm pour Node.js**, mais pour Puppet.

---

# 🔹 Organisation des modules dans la Forge

Un module publié sur la Forge contient :

* **Nom unique** : `auteur-nom` (ex. `puppet-nginx`, `puppetlabs-apache`).
* **Version** : chaque module a une version sémantique (ex. `7.0.1`).
* **Compatibilité** : Puppet version + OS supportés.
* **Documentation** : exemples d’utilisation.
* **Metadata** : fichier `metadata.json`.

---

# 🔹 Utilisation de Puppet Forge

## 📥 Installer un module

Depuis le Puppet Master :

```bash
puppet module install puppetlabs-apache
```

👉 Cela installe le module `apache` maintenu par Puppet Labs dans :

```
/etc/puppetlabs/code/environments/production/modules/
```

---

## 📦 Vérifier les modules installés

```bash
puppet module list
```

Exemple de sortie :

```
/etc/puppetlabs/code/environments/production/modules
├── puppetlabs-apache (v7.0.1)
├── puppetlabs-stdlib (v8.1.0)
└── puppetlabs-concat (v7.3.0)
```

---

## 🔄 Mettre à jour un module

```bash
puppet module upgrade puppetlabs-apache
```

---

## 🗑️ Désinstaller un module

```bash
puppet module uninstall puppetlabs-apache
```

---

# 🔹 Exemple concret avec Puppet Forge

Si tu veux installer **Apache** depuis la Forge :

### 1. Installer le module

```bash
puppet module install puppetlabs-apache
```

### 2. Utilisation dans `site.pp`

```puppet
node 'web01.example.com' {
  class { 'apache':
    default_vhost => true,
    mpm_module    => 'prefork',
  }
}
```

### 3. Résultat

* Package `apache2` installé.
* Service Apache activé.
* Vhost par défaut créé.

👉 Pas besoin d’écrire ton propre module !

---

# 🔹 Publier un module sur la Forge

1. Créer un compte sur [https://forge.puppet.com](https://forge.puppet.com).
2. Créer le module avec `puppet module generate auteur-nom`.
3. Compléter `metadata.json`.
4. Packager ton module :

   ```bash
   puppet module build
   ```
5. Publier :

   ```bash
   puppet module push pkg/auteur-nom-x.y.z.tar.gz
   ```

---

# 🔹 Résumé

* **Puppet Forge** = dépôt officiel de modules Puppet.
* Permet d’**installer** (`puppet module install`), **mettre à jour** ou **désinstaller** des modules.
* Les modules Forge sont prêts à l’emploi et bien documentés.
* Tu peux aussi **publier tes propres modules**.

---

👉 Veux-tu que je te prépare une **démonstration pratique complète** où on installe un module Forge (`puppetlabs-mysql`), puis on configure une base MySQL avec juste quelques lignes de code Puppet ?
