Run this to see all active clusters:
kind get clusters

🗑️ 2. Delete the specific cluster
kind delete cluster --name <cluster-name>

If you didn’t specify a name during creation, the default name is usually kind, so:
kind delete cluster


Or prune everything (⚠️ removes all stopped containers/images):
docker system prune -af


Applying the manifest
 apply -f manifest.yml

 deploymetn----> replicaset---->Pods