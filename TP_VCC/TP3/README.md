# Etape 1

## Architecture de la plateforme Calculator

![Architecture de la plateforme Calculator](./architecture.png)

# Etape 2

- Quels sont les différents rôles de la VM connectée à Internet dans votre architecture ?

    **Chaque VM contient un service de la calculatrice. La VM connectée à Internet a deux rôles. Premièrement, c'est la VM qui gère les requêtes : quand quelqu'un veut faire une addition, il envoie la requête à cette VM, qui la redirige vers la VM qui va faire le calcul. Deuxièmement, elle sert de proxy SSH : pour se connecter à une VM qui n'a pas d'IP flottante, on utilise ProxyJump. On se connecte d'abord à la VM avec l'IP flottante, puis on saute de celle-ci vers l'IP privée de la VM à laquelle on veut se connecter.**

- Quels avantages apporte ce déploiement par rapport à une exécution de tous les services sur une seule machine ?

    **Chaque service a besoin d'une certaine quantité de ressources de la machine. Mettre tous les services dans une seule VM implique de diviser les ressources entre eux, ce qui peut pénaliser les services qui ont besoin de plus de ressources que les autres. De plus, s'il arrive quelque chose à la VM, tous les services seront affectés. Séparer les services en créant une VM pour chacun nous aide à résoudre ces problèmes : par exemple, si la multiplication a besoin de plus de ressources, on peut redimensionner uniquement sa VM, et si la VM de l'addition tombe en panne, les autres services continuent de fonctionner.**

# Etape 3

- Quels flux réseau sont nécessaires au fonctionnement de votre application ?

    **Pour que l'application fonctionne, il y a d'abord un flux de l'utilisateur vers la VM-1 (calc-service), en HTTP / TCP sur le port 80. Ensuite, selon l'opération, il y a un autre flux de la VM-1 vers la VM qui va faire le calcul, en HTTP / TCP sur le port 50001 (addition), 50002 (soustraction), 50003 (multiplication) ou 50004 (division). Enfin, pour administrer et tester les VM, on a besoin du SSH (TCP 22) de notre machine vers la VM-1, puis de la VM-1 vers les autres VM avec ProxyJump, ainsi que de l'ICMP pour le ping entre les VM.**

- Pourquoi est-il préférable d’ouvrir uniquement les ports nécessaires plutôt que d’autoriser tout le trafic ?

    **Plus on ouvre de ports, plus on donne de possibilités d'attaque. On ouvre donc seulement ceux dont l'application a besoin, pour la sécurité des VM. Par exemple, le port 50001 de sum-service sert uniquement à recevoir les requêtes de la VM-1, il n'y a donc aucune raison de l'ouvrir à tout le monde. On peut l'autoriser seulement pour les VM qui appartiennent à notre groupe de sécurité.**

- Pouviez-vous utiliser Docker Compose pour déployer les services sur toutes les VM en simultané ? Pourquoi ?

    **Non, car Docker Compose ne fonctionne que sur une seule machine. Il peut lancer tous les conteneurs en une fois sur une même VM, mais il ne peut pas les répartir sur plusieurs VM. Dans notre architecture, il faut donc lancer chaque service sur sa propre VM. Pour déployer sur plusieurs machines en même temps, il faudrait un outil comme Docker Swarm ou Kubernetes.**