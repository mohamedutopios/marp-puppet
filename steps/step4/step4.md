Super 👍, tu as installé un module, maintenant voyons **comment l’utiliser dans Puppet**.

---

# 🔹 1. Rappel : où sont installés les modules ?

Quand tu installes un module via la Forge :

```bash
puppet module install puppetlabs-apache
```

👉 Il est placé par défaut dans :

```
/etc/puppetlabs/code/environments/production/modules/
```

---

# 🔹 2. Appeler un module dans `site.pp`

Le fichier principal **`site.pp`** (dans `manifests/`) associe les nœuds aux classes/modules.

### Exemple avec le module **apache**

```puppet
node 'web01.example.com' {
  include apache
}
```

👉 Sur `web01`, Puppet appliquera le module `apache` (classe principale définie dans `apache/manifests/init.pp`).

---

# 🔹 3. Utiliser des paramètres de classe

La plupart des modules sont **paramétrables**.

### Exemple avec `puppetlabs-apache`

```puppet
node 'web01.example.com' {
  class { 'apache':
    default_vhost => true,
    mpm_module    => 'prefork',
  }
}
```

👉 Ici, on surcharge certains paramètres fournis par la classe `apache`.

---

# 🔹 4. Exemple avec le module **mysql**

Installation :

```bash
puppet module install puppetlabs-mysql
```

Utilisation dans `site.pp` :

```puppet
node 'db01.example.com' {
  class { 'mysql::server':
    root_password           => 'StrongRootPass123!',
    remove_default_accounts => true,
  }

  mysql::db { 'myappdb':
    user     => 'myapp',
    password => 'MyAppPass!',
    host     => 'localhost',
    grant    => ['ALL'],
  }
}
```

👉 Résultat :

* Installe MySQL serveur.
* Configure le mot de passe root.
* Supprime les comptes par défaut.
* Crée une base `myappdb` avec un utilisateur `myapp`.

---

# 🔹 5. Vérifier l’application du module

Sur l’agent :

```bash
puppet agent -t
```

Exemple de sortie :

```
Notice: /Stage[main]/Mysql::Server::Install/Package[mysql-server]/ensure: created
Notice: /Stage[main]/Mysql::Server::Config/File[/etc/mysql/my.cnf]/content: content changed
Notice: /Stage[main]/Mysql::Server::Service/Service[mysqld]/ensure: ensure changed 'stopped' to 'running'
```

---

# 🔹 6. Organisation dans un module custom

Si tu crées ton propre module (ex. `nginx`), il sera utilisé de la même manière :

```puppet
node 'web02.example.com' {
  include nginx
}
```

Ou avec paramètres :

```puppet
class { 'nginx':
  worker_processes => 4,
}
```

---

✅ **Résumé**

* Un module est utilisé en **inclusant sa classe** dans `site.pp` ou un autre manifeste.
* Deux syntaxes principales :

  * `include nom_module` (simple, sans paramètres).
  * `class { 'nom_module': param => value }` (avec paramètres).
* Les modules Forge (`puppetlabs-apache`, `puppetlabs-mysql`, etc.) fournissent déjà des classes prêtes à l’emploi.
* Un simple `puppet agent -t` applique le module au nœud.

---

👉 Veux-tu que je te prépare un **TP pratique pas à pas** avec deux modules Forge (`apache` et `mysql`) où un nœud web appelle `apache` et un nœud DB appelle `mysql`, pour simuler une vraie infra 2-tiers ?
