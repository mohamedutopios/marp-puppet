Très bon point 👍 : après les ressources et leur organisation, la suite logique c’est la **gestion des contenus dynamiques** avec **templates** dans Puppet.
C’est une brique essentielle pour générer des fichiers de config adaptés selon les environnements, les variables ou les faits (`facter`).

---

# 🔹 1. Les fichiers statiques

Tu peux déployer des fichiers **tels quels** avec le type `file` et l’attribut `source` :

```puppet
file { '/etc/motd':
  ensure => file,
  source => 'puppet:///modules/base/motd',
}
```

👉 Ici Puppet copie un fichier figé `motd` depuis le module `base/files/motd`.

---

# 🔹 2. Les fichiers dynamiques : Templates

Quand un fichier doit changer selon l’OS, l’hostname, des variables… → on utilise un **template**.

Il existe deux systèmes :

## 🔸 a) ERB Templates

* **ERB** = Embedded Ruby.
* Ancien système, encore beaucoup utilisé.
* Extension : `.erb`.
* Contient du Ruby mélangé avec du texte.

📂 Exemple : `templates/nginx.conf.erb`

```erb
worker_processes <%= @worker_processes %>;

server {
  listen 80;
  server_name <%= @fqdn %>;

  root /var/www/html;
}
```

👉 `@worker_processes` et `@fqdn` viennent des variables passées depuis Puppet.

📂 Déclaration Puppet :

```puppet
class nginx (
  Integer $worker_processes = 2,
) {
  file { '/etc/nginx/nginx.conf':
    ensure  => file,
    content => template('nginx/nginx.conf.erb'),
  }
}
```

---

## 🔸 b) EPP Templates

* **EPP** = Embedded Puppet (langage DSL de Puppet).
* Plus moderne que ERB (pas besoin de Ruby).
* Extension : `.epp`.
* Contient du Puppet DSL au lieu de Ruby.

📂 Exemple : `templates/nginx.conf.epp`

```epp
worker_processes <%= $worker_processes %>;

server {
  listen 80;
  server_name <%= $facts['networking']['fqdn'] %>;

  root /var/www/html;
}
```

📂 Déclaration Puppet :

```puppet
class nginx (
  Integer $worker_processes = 2,
) {
  file { '/etc/nginx/nginx.conf':
    ensure  => file,
    content => epp('nginx/nginx.conf.epp', { 'worker_processes' => $worker_processes }),
  }
}
```

👉 Ici, on passe un **hash** de variables au template.

---

# 🔹 Comparaison ERB vs EPP

| Critère         | ERB (Embedded Ruby)  | EPP (Embedded Puppet)   |
| --------------- | -------------------- | ----------------------- |
| Langage utilisé | Ruby                 | DSL Puppet              |
| Extension       | `.erb`               | `.epp`                  |
| Ancienneté      | Historique, legacy   | Moderne, recommandé     |
| Simplicité      | Plus complexe (Ruby) | Plus simple, natif      |
| Support         | Toujours supporté    | Préféré depuis Puppet 4 |

---

# 🔹 3. Exemple complet

### 📂 Template `templates/motd.epp`

```epp
Welcome to <%= $facts['os']['name'] %> server!

This is <%= $facts['networking']['fqdn'] %>
Managed by Puppet.
```

### 📂 Classe Puppet `motd/manifests/init.pp`

```puppet
class motd {
  file { '/etc/motd':
    ensure  => file,
    content => epp('motd/motd.epp'),
  }
}
```

👉 Résultat sur un nœud Debian `web01` :

```
Welcome to Debian server!

This is web01.example.com
Managed by Puppet.
```

---

# 🔹 4. Quand utiliser quoi ?

* **Fichiers statiques** → si le contenu ne change pas.
* **ERB** → si tu as déjà un vieux module qui l’utilise (compatibilité).
* **EPP** → pour tous les nouveaux développements (plus simple, natif Puppet).

---

✅ **Résumé**

* `file` avec `source` → déployer fichiers statiques.
* `file` avec `content => template()` → ERB (Ruby).
* `file` avec `content => epp()` → EPP (DSL Puppet).
* ERB = historique, EPP = moderne & recommandé.

---

👉 Veux-tu que je prépare un **TP pratique** où tu déploies un `motd` différent selon **l’environnement Puppet** (`prod` vs `dev`), en utilisant **EPP Templates** ?
