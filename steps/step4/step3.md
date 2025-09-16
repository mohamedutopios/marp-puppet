Parfait 👍, voyons ensemble **comment installer un module Puppet** (soit depuis la **Forge**, soit manuellement).

---

# 🔹 1. Installation depuis Puppet Forge (méthode recommandée)

La commande de base est :

```bash
puppet module install <auteur>-<module>
```

### Exemple : installer **Apache**

```bash
puppet module install puppetlabs-apache
```

👉 Cela télécharge le module `puppetlabs-apache` depuis la Forge et l’installe dans :

```
/etc/puppetlabs/code/environments/production/modules/
```

---

# 🔹 2. Vérifier l’installation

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

👉 On voit bien que `apache` est installé.

---

# 🔹 3. Utiliser le module

Dans ton `site.pp` :

```puppet
node 'web01.example.com' {
  class { 'apache':
    default_vhost => true,
    mpm_module    => 'prefork',
  }
}
```

Puis sur l’agent :

```bash
puppet agent -t
```

👉 Puppet installe automatiquement Apache avec la configuration par défaut.

---

# 🔹 4. Installer une version spécifique

```bash
puppet module install puppetlabs-apache --version 6.0.0
```

---

# 🔹 5. Mettre à jour un module

```bash
puppet module upgrade puppetlabs-apache
```

---

# 🔹 6. Désinstaller un module

```bash
puppet module uninstall puppetlabs-apache
```

---

# 🔹 7. Installation manuelle (tar.gz ou Git)

Si tu as téléchargé un module (`.tar.gz`) ou cloné depuis Git :

### Depuis un `.tar.gz`

```bash
puppet module install /tmp/monmodule-1.0.0.tar.gz
```

### Depuis Git (manuel)

```bash
cd /etc/puppetlabs/code/environments/production/modules/
git clone https://github.com/monorg/monmodule.git monmodule
```

---

✅ **Résumé**

* `puppet module install auteur-module` → installe depuis la Forge.
* `puppet module list` → vérifier l’installation.
* `puppet module upgrade` → mise à jour.
* `puppet module uninstall` → suppression.
* Possible aussi d’installer un **tar.gz** ou un **repo Git**.

---

👉 Veux-tu que je te prépare un **exemple pratique pas à pas** avec l’installation d’un module Forge (`puppetlabs-mysql`), et que je te montre comment créer une **base de données MySQL en 3 lignes Puppet** ?
