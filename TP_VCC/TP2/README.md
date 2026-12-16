# Etape 1

- Quel est le rôle d’un réseau privé dans une infrastructure Cloud ? D’un routeur externe ?

    **On ne peut pas donner une IP publique à chaque VM parce qu'il n'y a pas beaucoup d'IP libres. On crée donc un réseau privé pour ces VM, où chacune a sa propre IP privée. Avec cette adresse, toutes les machines à l'intérieur du réseau privé peuvent communiquer entre elles. Les réseaux privés ne sont pas uniques : différents groupes dans OpenStack peuvent créer un réseau privé avec les mêmes adresses IP. Comme il est privé, il est seulement pour eux et n'est pas ouvert aux autres.**

    **Ensuite, on utilise un routeur externe, qui crée la communication entre les machines internes et externes. Il possède une IP publique, ce qui permet aux VM du réseau privé d'accéder à Internet. Pour qu'une machine externe puisse initier une connexion vers une VM, il faut en plus associer une IP flottante à cette VM.**

- Pourquoi un fournisseur Cloud propose-t-il autant de catégories de ressources différentes ?

    **Tout dépend des besoins de l'utilisateur. Un utilisateur qui veut faire des petits tests sur une VM n'a pas besoin d'une énorme quantité de ressources. Un utilisateur qui travaille avec du big data et fait beaucoup de calculs peut avoir besoin de plus de ressources. De plus, les fournisseurs Cloud ne sont pas gratuits : plus il y a de ressources, plus c'est cher. Un utilisateur qui n'a besoin que de peu de ressources préfère donc payer moins.**

- En observant la topologie générée par OpenStack, expliquez le chemin emprunté par un paquet réseau envoyé depuis l’extérieur vers une machine virtuelle sur net-discovery

    **Tout d'abord, il faut connecter notre machine au réseau de l'école via le VPN de l'INSA, parce que les routeurs et les VM créés avec OpenStack ne sont accessibles que depuis le réseau de l'école. Ensuite, disons qu'on veut ping une VM depuis notre machine : on envoie le paquet vers l'IP flottante de cette VM. Le paquet passe d'abord par le réseau de l'école, puis il arrive au routeur externe qui est relié au réseau des VM (net-discovery). Ce routeur remplace l'IP flottante par l'IP privée de la VM (DNAT) et lui transmet le paquet, si le groupe de sécurité l'autorise.**

# Etape 2

- Quelles sont les étapes nécessaires pour pouvoir se connecter en SSH à une nouvelle machine virtuelle OpenStack depuis la machine hôte ?

    **Tout d'abord, on crée un réseau privé et une interface dans le routeur pour pouvoir appliquer l'IP flottante à la VM. On crée aussi un groupe de sécurité qui autorise le SSH. Ensuite, on crée la VM et, en même temps, une clé SSH qui est utilisée pour se connecter au bash de la VM depuis la machine locale. Pour pouvoir utiliser cette clé, on la met dans le dossier `.ssh` qui contient toutes les clés. Une fois la VM active, on lui associe une IP flottante. Enfin, on se connecte au VPN de l'INSA et on tape la commande suivante pour pouvoir se connecter au bash :**

```bash
ssh -i ~/.ssh/<ssh-key-filename>.pem ubuntu@<floating-ip>
```

- Quel est le rôle de l’adresse IP privée, de l’adresse IP flottante et des Groupes de Sécurité dans cette connexion ?

    **L'IP privée sert à créer un réseau entre les VM. Dans cette connexion, c'est vers l'IP privée de la VM que le routeur transmet notre requête SSH. L'IP flottante sert à connecter une VM du réseau privé avec l'extérieur : c'est cette adresse qu'on écrit dans la commande `ssh`. Le groupe de sécurité sert à définir quels protocoles et quels ports peuvent être utilisés par les VM. Ici, il doit autoriser le SSH (port 22). Il est conseillé de ne pas autoriser tous les protocoles, pour la sécurité des VM.**

- Pourquoi OpenStack distingue-t-il une adresse IP privée d’une IP flottante publique, plutôt que d’attribuer directement une adresse publique à chaque machine virtuelle ?

    **Il y a énormément de VM créées et très peu d'IP publiques disponibles. De plus, l'IP flottante ne représente pas la VM, c'est le rôle de l'IP privée. Si chaque VM avait directement une IP publique, n'importe qui pourrait essayer d'y accéder, même pour des machines qui doivent rester internes comme une base de données. Enfin, s'il arrive quelque chose à la VM, on peut simplement passer l'IP flottante à une autre VM.**

# Etape 3

- Pourquoi les Security Groups sont-ils indispensables même lorsqu’une machine virtuelle possède une adresse IP publique ?

    **On utilise les groupes de sécurité pour la sécurité de la VM, afin de limiter les possibilités d'attaques. Même si la VM possède une IP publique, ça ne veut pas dire que tout doit être ouvert : au contraire, comme elle est joignable depuis Internet, n'importe qui peut essayer de l'attaquer. Par exemple, pour hello-api, on autorise uniquement les ports dont on a besoin, comme le port 5000 de l'application.**

- Décrivez le chemin parcouru par une requête HTTP envoyée depuis votre ordinateur jusqu’à l’application hello-api exécutée sur votre machine virtuelle.

    **Depuis mon ordinateur connecté au réseau de l'école (via le VPN de l'INSA), la requête HTTP est envoyée vers l'IP flottante de la VM, sur le port 5000. Elle passe par le réseau de l'école, puis elle arrive au routeur. Le routeur remplace l'IP flottante par l'IP privée de la VM et lui transmet la requête, si le groupe de sécurité autorise le port 5000. Une fois dans la VM, c'est le port 5000 qui permet d'envoyer la requête à l'application hello-api.**

# Etape 4

- Quelles différences existe-il entre une image officielle et un snapshot ?

    **Une image officielle est un package logiciel complet, avec un système d'exploitation propre. Un snapshot est une copie de l'état actuel de la VM, avec tout ce qu'on y a installé et configuré.**

- Quels avantages apporte le redimensionnement d’une machine virtuelle dans un environnement Cloud ?

    **Parfois, les besoins d'un programme qui tourne dans une VM peuvent commencer à augmenter. Sur une machine locale, c'est très difficile d'augmenter les ressources, mais c'est plus facile avec une VM dans un environnement Cloud : il suffit de changer sa flavor, sans avoir à tout réinstaller. Et si les besoins diminuent, on peut aussi réduire les ressources pour payer moins.**

- Dans quels contextes un administrateur système préférera-t-il créer une nouvelle machine à partir d’un snapshot plutôt que de repartir d’une image vierge ?

    **Si on veut transférer notre VM vers un autre environnement, c'est plus facile de le faire en utilisant un snapshot de la VM, alors que créer une nouvelle VM juste avec une image d'OS nous fait recommencer depuis le début. Un snapshot est aussi utile si la VM tombe en panne et qu'on veut la récupérer, ou si on veut créer plusieurs VM avec la même configuration.**