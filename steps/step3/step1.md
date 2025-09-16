Très bonne question 👌 parce qu’avec Puppet on parle beaucoup de **déclaratif** mais on peut aussi voir du **impératif** (même si c’est plus rare).
Je vais t’expliquer la différence, puis te montrer des exemples **comparés** dans Puppet.

---

# 📝 1. Approche impérative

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

---

# 📝 2. Approche déclarative (Puppet)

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

➡ Ici, on dit seulement :

* *Apache doit être installé*
* *Le service Apache doit être démarré et activé au boot*
* *Un fichier index.html doit contenir ce texte*

👉 Puppet décide :

* S’il faut installer Apache (ou pas si déjà installé).
* S’il faut démarrer Apache (ou pas si déjà démarré).
* S’il faut créer/mettre à jour `index.html`.

---

# 🆚 Comparaison

| Caractéristique       | Impératif                                                 | Déclaratif                                                        |
| --------------------- | --------------------------------------------------------- | ----------------------------------------------------------------- |
| **Description**       | Comment faire (procédure)                                 | Quoi obtenir (résultat)                                           |
| **Ordre d’exécution** | Critique (les étapes doivent suivre un ordre exact)       | Pas critique (Puppet calcule l’ordre en fonction des dépendances) |
| **Idempotence**       | Pas garanti (relancer peut réinstaller, écraser, planter) | Garanti (si l’état est déjà atteint, rien ne change)              |
| **Exemple**           | Script Bash, Chef en mode recette                         | Puppet, Terraform, Ansible (playbooks YAML)                       |

---

# 🎯 Dans Puppet : du déclaratif… mais aussi un peu d’impératif

Même si Puppet est **déclaratif par nature**, on peut introduire de l’**impératif** :

## Exemple 1 – Déclaratif classique

```puppet
package { 'nginx':
  ensure => installed,
}
```

➡ Nginx doit être installé, Puppet s’en occupe.

---

## Exemple 2 – Déclaratif + dépendance (ordering implicite)

```puppet
file { '/etc/nginx/nginx.conf':
  ensure  => file,
  source  => 'puppet:///modules/nginx/nginx.conf',
  require => Package['nginx'],
}
```

➡ Ici, Puppet sait qu’il doit d’abord installer `nginx` **avant** de gérer le fichier.

---

## Exemple 3 – Impératif (exec)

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

---

# 🔄 Résumé

* Puppet est **avant tout déclaratif** ✅ : tu décris *l’état final*.
* Le moteur Puppet calcule *comment y arriver* (installation, démarrage, création de fichiers).
* Mais Puppet permet aussi d’être **impératif** (via `exec`), quand on doit exécuter des commandes précises.
* 👉 Bonnes pratiques : utiliser le déclaratif (idempotence, lisibilité) et réserver l’impératif aux cas spéciaux.

---

Veux-tu que je prépare un **exercice pratique comparatif** :
➡ faire la même tâche (installer Apache + page HTML) en **impératif (exec)** et en **déclaratif (ressources Puppet)** pour bien voir la différence en action ?
