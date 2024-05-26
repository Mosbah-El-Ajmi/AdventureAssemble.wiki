# Résumé coaching 4 
```diff
+ Le groupe peut expliquer et justifier son choix de workflow git.
+ Le groupe peut montrer que tout est en place et que tous les membres du groupes utilisent déjà git pour le projet.

```
## 1. Explication et justification du git workflow utilisé

### Workflow Git Utilisé

1. **Branche Principale (Main)** :
   - La branche `main` est notre branche principale et stable. Nous la mettons à jour régulièrement et elle est déployée en production.
   - Toutes les modifications sont testées et validées avant d'être fusionnées dans `main`.

2. **Branches de Fonctionnalité** :
   - Les branches `Jerome_deploy`, `Jerome_modif`, `Harman`, `El-Ajmi` et `louis_dev` sont nos branches de fonctionnalité (ou de développement). Chaque développeur une branche séparée pour travailler sur une fonctionnalité spécifique ou un correctif de bug.
   - Par exemple, `Jerome_modif` représenter des modifications spécifiques faites par Jérôme.

3. **Pull Requests (PR)** :
   - Une fois que les modifications sur une branche de fonctionnalité sont prêtes, nous ouvrons une Pull Request pour révision. Les PR, comme les #88 et #90, permettent à d'autres développeurs de revoir le code, de faire des commentaires, et de valider les modifications avant qu'elles ne soient fusionnées dans `main`.
   - Ce processus nous aide à maintenir la qualité du code et à détecter les bugs ou les problèmes potentiels avant qu'ils n'atteignent la branche principale.

### Justification du Workflow

1. **Séparation des Tâches** :
   - En utilisant des branches de fonctionnalité, chaque développeur peut travailler indépendamment sur des parties spécifiques du projet sans interférer avec le travail des autres. Cela nous permet une gestion plus efficace des tâches et une meilleure organisation du projet.

2. **Qualité du Code** :
   - Les Pull Requests et les vérifications CI/CD assurent que seul le code testé et révisé est fusionné dans `main`. Cela maintient la stabilité et la qualité du code en production.

3. **Collaboration et Révision** :
   - Les PR permettent une collaboration efficace, où nous pouvons discuter et améliorer le code ensemble avant la fusion. Les revues de code favorisent le partage des connaissances et la détection précoce des problèmes.

4. **Flexibilité et Adaptabilité** :
   - Ce workflow nous permet une grande flexibilité. Les branches de fonctionnalité peuvent être créées et fusionnées au besoin, ce qui nous permet de nous adapter rapidement aux changements de priorités ou aux nouvelles exigences.
