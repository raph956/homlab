Mon homelab

J'ai monté ce homelab chez moi, sur mon PC, pour apprendre Linux, le réseau et un peu de cybersécurité en dehors des cours. Je suis en première année de BUT GEII à l'IUT de Nîmes, et comme ça m'intéresse, je le fais sur mon temps libre. L'idée c'était de partir de rien et d'arriver à un vrai serveur que je sécurise, que je pilote à distance et sur lequel j'héberge des services.

Tout tourne dans des machines virtuelles avec VirtualBox, sous Ubuntu Server.

Comment c'est monté

J'ai deux serveurs Linux. Le premier s'appelle srv-homelab, le deuxième est un clone qui me sert à héberger les services (le site web et la surveillance).

Chaque machine a deux cartes réseau. La première est en NAT, elle sert à aller sur Internet et à me connecter en SSH depuis Windows. La deuxième est sur un réseau privé entre mes deux machines, que j'ai appelé labnet. Sur ce réseau je leur ai donné une adresse fixe avec netplan : 192.168.50.1 pour la première, 192.168.50.2 pour la deuxième.

Ce que j'ai fait
Installer et protéger le serveur

J'ai installé Ubuntu Server, créé mon utilisateur, mis le système à jour avec apt, puis installé un pare-feu avec ufw. Un truc à savoir : il faut autoriser le SSH avant d'allumer le pare-feu, sinon on se bloque soi-même.

bash
sudo ufw allow ssh
sudo ufw enable
Piloter le serveur depuis Windows en SSH

Comme le serveur est en NAT, Windows ne le voit pas directement. J'ai créé une redirection de port dans VirtualBox (le port 2222 de Windows vers le port 22 du serveur), et je me connecte depuis PowerShell.

powershell
ssh carathur@localhost -p 2222

Au début ça bloquait, la connexion restait dans le vide. J'ai fini par trouver que mon pare-feu bloquait le port 22 quand ça venait du réseau, alors que ça passait en local. Il a fallu autoriser le SSH dans ufw. C'est le genre de panne que je voulais apprendre à régler tout seul.

Relier les deux machines

J'ai cloné le premier serveur pour en avoir un deuxième, ajouté une carte réseau en réseau interne sur les deux, et donné une IP fixe à chacune avec netplan (le fichier est dans ce dépôt). Pour vérifier qu'elles se parlent, je fais un ping de l'une vers l'autre.

bash
ping 192.168.50.1

Ça répond, donc elles communiquent bien.

Héberger un site web avec Docker

J'ai installé Docker, puis lancé un serveur web nginx dans un conteneur. J'ai ouvert le port dans le pare-feu et fait une redirection de port pour le voir depuis Windows.

bash
sudo docker run -d --restart unless-stopped -p 8080:80 nginx
sudo ufw allow 8080

Depuis Windows, sur http://localhost:8080, la page de nginx s'affiche.

Surveiller les services

J'ai lancé Uptime Kuma, toujours avec Docker. C'est un tableau de bord qui vérifie en continu si mes services tournent et qui les affiche en vert quand tout va bien. Comme pour nginx, j'ai ouvert le port dans le pare-feu et fait une redirection de port, et j'ouvre le tableau de bord depuis Windows sur http://localhost:3001.

bash
sudo docker run -d --restart unless-stopped -p 3001:3001 louislam/uptime-kuma:1
sudo ufw allow 3001

Petit piège que j'ai rencontré : comme Uptime Kuma est lui-même dans un conteneur, pour lui "localhost" c'est lui-même. Pour qu'il arrive à joindre nginx, j'ai utilisé l'adresse 172.17.0.1, qui est la machine hôte vue depuis Docker.

La suite

J'aimerais monter une machine Kali et une machine volontairement vulnérable, dans un réseau isolé, pour m'entraîner à repérer des failles avec nmap.

Raphaël Blain, BUT GEII, IUT de Nîmes.
