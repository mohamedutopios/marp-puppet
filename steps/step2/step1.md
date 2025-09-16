Parfait 👍 je vais t’expliquer le **fonctionnement général de Puppet**, étape par étape, avec une vision claire du cycle complet.

---

# ⚙️ Fonctionnement général de Puppet

Puppet repose sur une logique **maître / agent** (mais peut aussi tourner en standalone avec `puppet apply`).

---

## 🔹 1. Définition de la configuration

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

---

## 🔹 2. Compilation côté **Puppet Master**

1. L’**agent Puppet** (installé sur chaque nœud) contacte régulièrement le **Puppet Master** (toutes les 30 minutes par défaut).
2. Le Puppet Master reçoit la requête et :

   * Identifie le nœud (hostname, certificat SSL).
   * Récupère ses **facts** (infos système via **Facter** : OS, IP, RAM, etc.).
   * Compile un **catalogue** spécifique pour ce nœud.

👉 Le **catalogue** est une version compilée des manifests adaptée à la machine.

---

## 🔹 3. Application côté **Puppet Agent**

1. L’agent reçoit le **catalogue**.
2. Il applique les changements nécessaires pour que la machine corresponde à l’état décrit.

   * S’il manque un package → installation.
   * Si un service est arrêté → démarrage.
   * Si un fichier n’a pas le bon contenu → mise à jour.
3. Puppet applique les changements de manière **idempotente** (aucun effet si la machine est déjà conforme).

---

## 🔹 4. Reporting et suivi

* Une fois l’application terminée, l’agent envoie un **rapport** au Puppet Master.
* Le rapport peut être stocké dans **PuppetDB**.
* L’administrateur peut consulter l’état de chaque machine (changement appliqué, conformité, erreurs).

---

## 🔹 Cycle Puppet (maître/agent)

```
[ Manifests (.pp) ]   --->   [ Puppet Master ]   --->   [ Catalog pour un node ]
                                               <---   [ Facts (inventaire) ]

[ Puppet Agent ]   --->   [ Demande de config ]
[ Puppet Agent ]   <---   [ Catalogue reçu ]
[ Puppet Agent ]   --->   [ Applique et envoie rapport ]
```

---

## 🔹 Modes d’exécution

* **Mode maître/agent** (classique)
  → Automatisé, vérification toutes les 30 min.
* **Mode standalone (`puppet apply`)**
  → Pas besoin de serveur Puppet, utile pour des tests ou petites infrastructures.

---

## 🔹 Caractéristiques importantes

* **Déclaratif** → on décrit *quoi* on veut, pas *comment*.
* **Idempotent** → exécuter 10 fois le même manifeste ne change rien si l’état est déjà conforme.
* **Basé sur les facts** → chaque machine adapte sa configuration à ses caractéristiques (OS, IP, etc.).
* **Audit et traçabilité** → Puppet garde l’historique des changements appliqués.

---

👉 En résumé :

1. Tu décris l’état désiré dans les manifests.
2. Le Master compile un catalogue adapté.
3. L’Agent applique et maintient la conformité.
4. Les rapports sont envoyés pour suivi et audit.

---

Veux-tu que je te fasse un **exemple complet d’un cycle Puppet** (avec un manifeste simple, les facts récupérés, le catalogue généré et le rapport) comme si on le voyait en vrai dans un run Puppet ?
