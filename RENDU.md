# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom : ALEXANDRE DAUVEL**
**Groupe : I2-APP-RS1**

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   >La commande affiche 3 noeuds au total :
      - 1 noeud control-plane (master : k3d-lab-server-0), qui gère le cluster et prend les décisions concernant l'orchestration des applications.
      - 2 noeuds workers (agents : k3d-lab-agent-0 et k3d-lab-agent-1), qui exécutent les pods et les applications déployées.
   
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   >Elle affiche les conteneurs Docker en cours d'exécution. On retrouve notamment les conteneurs correspondant aux trois nœuds Kubernetes du cluster. De plus, dans k3d, un noeud est concrètement un conteneur Docker qui exécute k3s, une distribution légère de Kubernetes. Chaque conteneur représente donc une machine du cluster.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   >Elle crée un Deployment nommé web, qui gère un ReplicaSet. Celui-ci assure le maintien du pod nginx. Et ensuite, la commande *kubectl expose deployment web --port=80* crée ensuite un Service qui permet d'accéder au pod sur le port 80.
   
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   >Après la suppression du pod, Kubernetes en a automatiquement créé un nouveau avec un nom différent (web-68d995574f-lcr7p -> web-68d995574f-dlrwq). Cela est dû au deployment qui gère le nombre de réplicas souhaité grâce au ReplicaSet. Il surveille l'état du cluster et recrée automatiquement les pods supprimés afin de maintenir l'application disponible.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   >Non, la modification a été effectuée directement dans le système de fichiers du conteneur avec la commande kubectl exec. Cette modification n'était pas enregistrée dans une configuration persistante, donc lorsqu'un nouveau pod a été créé, il est du coup reparti de l'image nginx d'origine et a donc retrouvé sa page d'accueil par défaut.

6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   >Car il était lié au pod qui avait été supprimé. Lorsque il a disparu, le tunnel a perdu sa connexion avec sa cible. Mais ducoup même si Kubernetes crée automatiquement un nouveau pod, l'ancien tunnel ne se reconnecte pas automatiquement. Il faut donc relancer la commande kubectl port-forward pour établir une nouvelle connexion. Même si Kubernetes crée automatiquement un nouveau pod, l'ancien tunnel ne se reconnecte pas automatiquement. Il faut donc relancer la commande *kubectl port-forward* pour établir une nouvelle connexion.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   >*kubectl create* est une approche impérative, on donne directement des commandes à Kubernetes pour créer des ressources, alors que *kubectl apply* est une approche déclarative : on décrit l'état souhaité des ressources dans des fichiers YAML. Kubernetes compare cet état avec celui du cluster et effectue les modifications nécessaires pour les faire correspondre.

8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >Il permet à un Service d'identifier les pods auxquels il doit envoyer le trafic grâce à leurs labels. Donc si aucun pod ne correspond au selector, le Service ne trouve aucune cible et ne possède aucun endpoint, ill existe toujours, mais les requêtes ne peuvent pas être transmises à l'application.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   NAME                   READY   STATUS    RESTARTS   AGE     IP          NODE               NOMINATED NODE   READINESS GATES
   site-75775484b-8mstw   1/1     Running   0          7m13s   10.42.2.7   k3d-lab-server-0   <none>           <none>
   site-75775484b-stdzh   1/1     Running   0          22s     10.42.0.6   k3d-lab-agent-0    <none>           <none>
   site-75775484b-vbd25   1/1     Running   0          22s     10.42.1.6   k3d-lab-agent-1    <none>           <none>
   ```

10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Le nouveau pod avait le statut ErrImagePull, puis généralement ImagePullBackOff. Cela vient du fait que l'image nginx avec le tag 9.99 ne peut pas être récupérée depuis le registre Docker.C'est la commande *kubectl describe pod <nom-du-pod>* qui m'a permit de trouver la cause exacte dans la section Events, notamment l'erreur de récupération de l'image.



11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    >Côté cluster, oui : le rolling update a créé un nouveau pod (nginx:9.99) qui n'a jamais pu démarrer (ErrImagePull/ImagePullBackOff), donc il n'est jamais passé Ready et la mise à jour s'est bloquée. Les 3 anciens pods (nginx:1.28) sont restés en Running, et le Service n'envoie du trafic qu'aux pods Ready : l'application restait donc disponible.
    > Côté navigateur, en revanche, ma page n'était plus accessible : le `kubectl port-forward` s'était arrêté (Exit 1). Ce pod ayant été remplacé pendant les mises à jour, le tunnel a perdu sa cible et ne s'est pas reconnecté. Il a fallu que je le relance. Le site n'était donc pas en panne, c'était mon tunnel qui l'était.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    >https://solid-bassoon-q77pp477pwqp26597-8585.app.github.dev/

13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >Oui, `kubectl get deploy mario` retrouve le Deployment créé via Portainer. Les deux parlent au même composant : l'API Server du control plane. Le Deployment est standard, avec seulement des labels `io.portainer.kubernetes.application.*` ajoutés par Portainer.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >A : Ingress Traefik, le site répond sur le port 8081 et reste accessible quand je supprime un pod.
    > B : readinessProbe et resources ajoutées. Avec `/nope`, le nouveau pod reste en 0/1 et les anciens continuent de servir.
    > C : après le drain, les pods ont été replacés sur les autres nœuds. Ils ne reviennent pas seuls après le uncordon, car le scheduler ne rééquilibre pas les pods existants.
    > D : seconde copie du site déployée dans le namespace prod.

---

**Score obtenu avec `./scripts/check.sh` :** 18 / 18 (le premier test mettait 17/18 car il y a le mot 'TODO' en commentaire dans l'en-tête du fichier deployment.yaml).

```
@KOR0N ➜ /workspaces/atelier-kubernetes (main) $ ./scripts/check.sh

Exercice 1 — Cluster
  ✔ Le cluster k3d 'lab' existe
  ✔ 3 nœuds sont Ready (1 server + 2 agents)
  ✔ Le port 8081 est relié au load balancer

Exercice 2 — Premier déploiement
  ✔ Le Deployment 'web' est disponible
  ✔ Le Service 'web' existe

Exercice 4 — Déclaratif
  ✔ Les TODO des manifestes k8s/site/ sont complétés
  ✔ Le Deployment 'site' est disponible
  ✔ 'site' utilise la ConfigMap 'site-html'
  ✔ Le Service 'site' a des endpoints

Exercice 5 — Scaling & mises à jour
  ✔ 'site' a au moins 3 réplicas prêts
  ✔ Les pods 'site' sont répartis sur ≥ 2 nœuds
  ✔ L'image de 'site' est versionnée (nginx:x.y)
  ✔ Au moins une mise à jour a été déployée

Exercice 6 — Portainer & Mario
  ✔ Portainer est disponible
  ✔ Le Deployment 'mario' est disponible

Bonus
  ✔ A — L'Ingress 'site' répond sur le port 8081
  ✔ B — 'site' a une readinessProbe
  ✔ B — 'site' a des limites de ressources

Score : 18 / 18  (l'exercice 3 n'est pas vérifiable automatiquement)
```