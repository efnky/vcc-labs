# Etape 1

- Quel est le rôle de VM-K8s dans l’architecture mise en place ? Quelle est la différence entre cette machine et les nœuds workers ?

    **VM-K8s est le master node du cluster créé avec Kubernetes. C'est la machine qui contrôle les workers et depuis laquelle on configure le cluster : par exemple, c'est elle qui décide sur quel worker chaque Pod va tourner. Les worker nodes, eux, sont les machines qui font tourner les conteneurs d'un programme à l'aide des Pods.**

- Pourquoi le Docker Registry et le master Kubernetes sont-ils installés sur deux VMs différentes ?

    **Un programme peut contenir des images lourdes, et les mettre sur le master n'est pas une bonne option en termes d'espace : si elles remplissent son disque, c'est tout le control plane qui peut être affecté. De plus, si les images étaient sur le master et qu'il lui arrivait quelque chose, on pourrait perdre le master et les images en même temps, et les workers ne pourraient plus les récupérer. C'est pourquoi il est préférable de mettre les images dont le cluster a besoin dans une VM séparée, le Docker Registry, afin d'isoler les deux rôles.**

- Le script d’installation vous a permis d’installer Kubernetes sans exécuter manuellement toutes les commandes nécessaires. Citez les opérations importantes réalisées par le script master et expliquez très brièvement en quoi elles sont nécessaires au fonctionnement du cluster.

    **Le script commence par désactiver le swap, qui sert à aider quand la RAM est surchargée. Ne pas le désactiver peut ralentir le cluster : on préfère qu'un Pod qui surcharge la RAM soit arrêté puis relancé. Ensuite, on crée un environnement où les Pods peuvent communiquer facilement entre eux, dans la même VM ou avec d'autres VM.**

    **Puis le script installe containerd, qui est une couche de l'architecture de Docker et qui fait tourner les conteneurs. Kubernetes n'a pas besoin de Docker pour faire tourner les conteneurs, il utilise directement containerd. Le script installe aussi kubeadm, kubelet et kubectl. kubeadm crée le control plane, qui contient l'API server (reçoit les requêtes), etcd (stocke les informations), le controller manager (vérifie que l'état du cluster correspond à ce qu'on a demandé) et le scheduler (choisit sur quel nœud chaque Pod va tourner). kubelet fait tourner les conteneurs des Pods sur les workers, et kubectl nous permet de voir ce qui se passe dans le cluster et de le gérer.**
    
    **Ensuite, on configure kubectl pour pouvoir exécuter ses commandes sur notre cluster. Enfin, on crée un token pour que les workers puissent rejoindre le cluster.**

# Etape 2

- Quel est le rôle d’un Deployment dans Kubernetes ? Pourquoi ne déploie-t-on pas directement un Pod ?

    **Le Deployment sert à donner à Kubernetes les informations dont il a besoin pour créer les Pods de l'application, comme l'image à utiliser et le nombre de replicas. On ne déploie pas directement un Pod parce que, si on le supprime, on se retrouve avec 0 Pod. Avec un Deployment, on a défini qu'il doit toujours y avoir 1 Pod qui fait tourner l'image, donc si le Pod est supprimé, Kubernetes en recrée un.**

- Quelle est la différence entre une image Docker, un Pod et un Deployment ? Comment les 3 sont-ils liés ?

    **Une image est un package qui contient tout ce qu'il faut pour faire tourner une application. Un Pod est l'endroit, avec des ressources définies, où le worker fait tourner un conteneur créé à partir de cette image. Le Deployment sert à définir combien de Pods doivent être créés pour faire tourner l'image. Les trois sont liés : le Deployment crée les Pods, et les Pods font tourner les images sous forme de conteneurs.**

- Expliquez le principe de réconciliation. Quelle composante Kubernetes est responsable de ce comportement ?

    **L'idée principale est d'éviter les problèmes qui affecteraient la continuité de fonctionnement d'une application. Kubernetes compare en permanence l'état désiré (par exemple 1 Pod, défini dans le Deployment) avec l'état réel du cluster. S'il arrive quelque chose à un Pod et que les deux états ne correspondent plus, il crée un nouveau Pod qui fait tourner le même conteneur que le précédent. La composante du control plane responsable de ce comportement est le controller manager.**

# Etape 3

- Pourquoi ne peut-on pas simplement utiliser l’adresse IP du Pod calculator-calc pour permettre à un utilisateur d’accéder à l’application ?

    **L'adresse IP du Pod est une adresse privée : depuis l'extérieur, on ne peut pas envoyer directement une requête à un Pod avec une IP privée. La requête doit d'abord passer par un Service (de type NodePort), qui va la diriger vers le Pod. De plus, quand un Pod est supprimé et qu'un nouveau Pod est créé, celui-ci reçoit une nouvelle adresse IP. La requête n'arriverait donc jamais à destination, parce que l'ancienne adresse n'existe plus.**

- Comment Kubernetes sait-il que le Service calculator-calc doit transmettre les requêtes au Pod de calculator-calc ?

    **Le Service vérifie les labels des Pods. Dans le Deployment, on donne aux Pods le label `app: calculator-calc`, et dans le Service on met le même label dans le `selector`. Le Service transmet donc les requêtes aux Pods qui ont ce label, même si un Pod est recréé avec une nouvelle adresse IP.**

- Quelle est la différence entre le port exposé, le port cible et le NodePort utilisés dans votre architecture ?

    **Le NodePort est le port ouvert sur les VM du cluster, c'est celui qu'on utilise pour accéder à l'application depuis l'extérieur du cluster. Le port exposé est le port du Service, sur lequel il reçoit les requêtes à l'intérieur du cluster. Le port cible est le port du conteneur dans le Pod, c'est là que le Service envoie la requête et que l'application écoute.**

# Etape 4

- Pourquoi les quatre microservices utilisent-ils un port de type ClusterIP, tandis que calc-service utilise un port de type NodePort ?

    **Le NodePort écoute à l'extérieur. Comme on veut que calc-service reçoive la requête en premier et communique avec l'extérieur, on lui donne un NodePort. Le ClusterIP écoute à l'intérieur du cluster. Comme on ne veut pas que les quatre autres microservices soient accessibles depuis l'extérieur, on leur donne un ClusterIP. À noter qu'un ClusterIP ne les limite pas uniquement à calc-service : ils restent accessibles par n'importe quel Pod du cluster.**

- Comment Kubernetes permet-il au frontend de contacter le backend sans connaître l’adresse IP du Pod ?

    **Le frontend n'a pas besoin de l'IP du Pod, il utilise le nom du Service. Par exemple, pour faire une addition, calc-service envoie la requête à `http://calculator-sum:50001`. Le DNS du cluster traduit ce nom en l'adresse IP du Service, qui ne change pas. Une fois la requête arrivée au Service, celui-ci trouve le bon Pod grâce à son label et lui transmet la requête.**

- On propose de configurer le frontend avec l’adresse IP actuelle des Pods backend (sum, sub...), par exemple `http://10.x.x.x:<PORT>`. Pourquoi cette solution n’est-elle pas adaptée à Kubernetes ?

    **S'il arrive quelque chose au Pod, le nouveau Pod créé aura une nouvelle adresse IP. On ne pourra donc plus envoyer de requête à l'adresse IP écrite en dur, et il faudra vérifier et changer l'adresse manuellement. De plus, si on veut que le cluster crée plusieurs replicas, on aura plusieurs Pods avec chacun sa propre adresse IP. Avec une IP en dur, les requêtes iraient toujours vers un seul Pod et les autres ne serviraient à rien, alors qu'un Service répartit les requêtes entre tous les Pods.**