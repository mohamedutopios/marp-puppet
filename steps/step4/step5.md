Excellent 👌, tu veux passer à l’**outillage de développement Puppet**.
C’est là que le **Puppet Development Kit (PDK)** entre en jeu.

---

# 🔹 Définition

Le **Puppet Development Kit (PDK)** est un **ensemble d’outils fournis par Puppet** pour :

* Créer rapidement des **modules Puppet** conformes aux bonnes pratiques.
* Générer automatiquement la **structure d’un module**.
* Valider la **syntaxe** et les **standards de style**.
* Lancer des **tests unitaires** (RSpec, rspec-puppet).
* Publier sur la **Forge Puppet**.

👉 Bref, c’est le **“SDK” officiel pour Puppet**.

---

# 🔹 Installation du PDK

### Linux (Debian/Ubuntu)

```bash
wget https://apt.puppet.com/puppet-tools-release-focal.deb
sudo dpkg -i puppet-tools-release-focal.deb
sudo apt-get update
sudo apt-get install pdk
```

### RHEL / CentOS / Alma / Rocky

```bash
sudo rpm -Uvh https://yum.puppet.com/puppet-tools-release-el-8.noarch.rpm
sudo dnf install pdk
```

### Vérifier l’installation

```bash
pdk --version
```

---

# 🔹 Utiliser le PDK

## 1️⃣ Créer un module

```bash
pdk new module nginx
```

Cela génère une arborescence complète :

```
nginx/
├── manifests/
│   └── init.pp
├── templates/
├── files/
├── metadata.json
├── README.md
├── spec/           # tests unitaires
└── .gitignore
```

---

## 2️⃣ Créer une classe

```bash
cd nginx
pdk new class install
```

Cela crée `manifests/install.pp` :

```puppet
class nginx::install {
  package { 'nginx':
    ensure => installed,
  }
}
```

---

## 3️⃣ Créer une définition de ressource

```bash
pdk new defined vhost
```

---

## 4️⃣ Vérifier la syntaxe et le style

```bash
pdk validate
```

👉 Vérifie : syntaxe Puppet, style de code, metadata, templates, etc.

---

## 5️⃣ Lancer les tests unitaires

```bash
pdk test unit
```

👉 Exécute les tests RSpec générés automatiquement.

---

## 6️⃣ Préparer la publication du module

```bash
pdk build
```

👉 Produit un paquet `.tar.gz` dans `pkg/` prêt à être poussé sur la **Forge Puppet** :

```bash
pdk release publish
```

---

# 🔹 Avantages du PDK

✅ Crée des modules **standardisés** conformes aux guidelines Puppet.
✅ Intègre **tests et CI/CD** dès le départ.
✅ Facilite la **publication sur la Forge**.
✅ Compatible **Linux, macOS, Windows**.
✅ Aide à écrire du code **maintenable et validé**.

---

# 🔹 Exemple pratique (workflow)

1. Créer un module :

   ```bash
   pdk new module apache
   ```
2. Ajouter une classe `install` :

   ```bash
   pdk new class install
   ```
3. Ajouter une classe `service` :

   ```bash
   pdk new class service
   ```
4. Vérifier le code :

   ```bash
   pdk validate
   ```
5. Tester :

   ```bash
   pdk test unit
   ```
6. Builder et publier sur Forge :

   ```bash
   pdk build
   pdk release publish
   ```

---

✅ **Résumé**

* **PDK = Puppet Development Kit** → outil officiel pour créer, tester, packager et publier des modules.
* Commandes principales :

  * `pdk new module` → créer un module.
  * `pdk new class` → ajouter une classe.
  * `pdk validate` → valider la syntaxe et le style.
  * `pdk test unit` → lancer les tests.
  * `pdk build` → packager.
  * `pdk release publish` → publier sur Forge.

---

👉 Veux-tu que je prépare un **TP pratique complet avec PDK** où tu crées ton propre module `motd` (Message of the Day), tu le testes avec `pdk validate` + `pdk test`, et tu le packages comme si tu voulais l’envoyer sur Puppet Forge ?
