# Rendu — Atelier Kubernetes

**Nom / Prénom :** ZILI Salah
**Groupe :** RS1

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > La commande affiche trois nœuds, tous à l'état Ready. Le nœud `k3d-lab-server-0` joue le rôle de control-plane : c'est lui qui pilote le cluster et décide où placer les pods. Les deux autres, `k3d-lab-agent-0` et `k3d-lab-agent-1`, sont des workers chargés de faire tourner les applications.

2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > On y voit quatre conteneurs : trois conteneurs `rancher/k3s`, un pour chaque nœud, et `k3d-lab-serverlb`, un load balancer qui expose le port 8081 et l'API du cluster. Dans k3d, un nœud n'est donc pas une vraie machine mais un simple conteneur Docker dans lequel tourne k3s, une version allégée de Kubernetes.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > La commande crée un Deployment `web`. Celui-ci génère à son tour un ReplicaSet, qui crée lui-même le pod `web-...`. Le Service `web`, lui, n'apparaît qu'après la commande `kubectl expose`.

4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Un nouveau pod, avec un nom différent, a été recréé presque instantanément. Le ReplicaSet surveille en permanence le nombre de pods demandé par le Deployment et en relance un dès qu'il en manque. C'est ce mécanisme d'auto-réparation qui rend Kubernetes résilient.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non, la page nginx par défaut est revenue. Le nouveau pod est reparti de l'image d'origine, et comme le système de fichiers d'un conteneur est éphémère, ma modification a disparu avec l'ancien pod. Pour qu'un changement persiste, il doit être dans l'image ou dans un volume.

6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Même lancé sur un Service, le `port-forward` se connecte à un seul pod, choisi au démarrage. Une fois ce pod supprimé, le tunnel n'avait plus de destination : j'ai dû le relancer pour retrouver l'accès au site.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > `kubectl create` est une commande impérative : elle crée un objet et échoue si celui-ci existe déjà. `kubectl apply` est déclarative : on décrit l'état souhaité dans un fichier YAML, et Kubernetes crée ou met à jour l'objet pour s'y conformer. On peut la relancer après chaque modification, ce qui fait du fichier la référence de la configuration.

8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le `selector` indique au Service quels pods doivent recevoir le trafic, en se basant sur leurs labels (ici `app: site`). S'il ne correspond à aucun pod, le Service existe bien mais n'a aucun endpoint : toutes les requêtes échouent.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.

```
NAME                    READY   STATUS    RESTARTS   AGE   IP          NODE               NOMINATED NODE   READINESS GATES
site-5cc664db9c-gsdgg   1/1     Running   0          15m   10.42.1.7   k3d-lab-agent-1    <none>           <none>
site-5cc664db9c-r4rkc   1/1     Running   0          15m   10.42.2.7   k3d-lab-server-0   <none>           <none>
site-5cc664db9c-xchzr   1/1     Running   0          15m   10.42.0.8   k3d-lab-agent-0    <none>           <none>
```
   > Les trois réplicas sont répartis sur les trois nœuds du cluster, un par nœud : si l'un d'eux tombe, le site reste servi par les deux autres.


10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Le nouveau pod est resté bloqué sans jamais démarrer, en passant par les statuts ErrImagePull puis ImagePullBackOff, car la version 9.99 de nginx n'existe pas. La commande `kubectl describe pod <nom-du-pod>` m'a donné l'explication dans la section Events.

11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui, le site n'a jamais été coupé. Lors d'une mise à jour progressive, Kubernetes ne supprime les anciens pods qu'une fois les nouveaux prêts. Les trois pods en nginx:1.28 sont donc restés actifs et le Service a continué à leur envoyer le trafic. J'ai ensuite annulé la mise à jour avec `kubectl rollout undo deploy/site`.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://vigilant-couscous-g4p5777j4wrphwr5p-8585.app.github.dev/

13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > Oui, ils s'adressent tous les deux à l'API Server de Kubernetes. Avec `kubectl get deploy mario -o yaml`, on retrouve un Deployment identique sur le fond à ceux créés en ligne de commande, à quelques annotations ajoutées par Portainer près. Portainer n'est finalement qu'une interface graphique posée sur la même API.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > J'ai réalisé les bonus A et B. Pour le bonus A, j'ai créé un Ingress `site` géré par Traefik, qui rend le site accessible sur le port 8081 sans port-forward. Pour le bonus B, j'ai ajouté au Deployment une readinessProbe, qui vérifie que nginx répond avant de lui envoyer du trafic, ainsi que des requests et limits de CPU et de mémoire pour encadrer ses ressources.

---

**Score obtenu avec `./scripts/check.sh` :** 18 / 18
