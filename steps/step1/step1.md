
La **configuration automatisée** (ou *automated configuration management*) est une pratique qui consiste à utiliser des outils et des scripts pour installer, configurer et maintenir automatiquement les systèmes informatiques (serveurs, applications, réseaux, conteneurs, etc.), plutôt que de le faire manuellement.

En d’autres termes, c’est une approche qui permet de **décrire l’état souhaité d’une infrastructure ou d’un service dans des fichiers de configuration**, puis de laisser un outil appliquer et maintenir cet état.

---

## 🎯 Objectifs

* **Éliminer les interventions manuelles** sources d’erreurs et de pertes de temps.
* **Assurer la cohérence** entre différents environnements (développement, test, production).
* **Accélérer les déploiements** en automatisant les étapes répétitives.
* **Faciliter la traçabilité et la reproductibilité** des configurations (infrastructure as code).
* **Réduire les coûts** liés à l’administration et aux erreurs humaines.

---

## 🔧 Outils de configuration automatisée

* **Puppet** (déclaratif, modèle maître/agent).
* **Chef** (recettes en Ruby).
* **Ansible** (playbooks YAML, sans agent, basé sur SSH).
* **SaltStack** (modèle maître/minion, ou sans maître).
* **Terraform** (plutôt pour le provisionnement, mais souvent utilisé avec les outils ci-dessus).

---

## 📚 Approches

* **Impérative** : on décrit *comment* atteindre l’état final (suite d’instructions).
  👉 Exemple : script shell qui installe Apache, copie un fichier de config, démarre le service.
* **Déclarative** : on décrit *l’état final souhaité*, et l’outil se charge d’y parvenir.
  👉 Exemple Puppet/Ansible : “le service Apache doit être installé, activé et démarré”.

---

## 🕰️ Historique rapide

* **Années 1990** : administration manuelle (scripts shell, batch).
* **Années 2000** : apparition d’outils comme CFEngine, puis Puppet et Chef.
* **Années 2010** : montée en puissance d’Ansible, SaltStack, Terraform → *Infrastructure as Code*.
* **Aujourd’hui** : la configuration automatisée est une **pratique standard en DevOps** et dans le Cloud.

---

## ✅ Exemple concret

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

---

Veux-tu que je t’explique **la différence entre configuration automatisée et provisionnement automatisé** (souvent confondus dans le Cloud et DevOps) ?
