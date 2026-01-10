# Troubleshooting Serveur Web Woodytoys

- Auteur : Henskens Emilien
- Date : 22/12/2025
- Usage des IAGs : Correction de l'orthographe et de la grammaire. 


## 1. Bug Report

Description de la structure du système : <br>
Notre problème se situe sur l'infrastructure réseau « Woodytoys.lab ». Le service touché par cette panne est le serveur web hébergé sur la machine www (IP : 192.168.0.4).

Circonstances de l'anomalie : <br>
Le bug survient lorsqu'un client tente d'accéder à la racine du site web.

Bug observé : <br>
Le serveur retourne un code d'erreur 404 Not Found. La page et son contenu ne s'affichent pas, alors que nous constatons que l'accès direct au fichier (http://www.woodytoys.lab/index.html) fonctionne sans problème.
<br>
<br>
<img width="804" height="260" alt="1-links-http-www-woodytoys-lab" src="https://github.com/user-attachments/assets/124a1a26-6641-4738-ac5c-d97c541a69f1" />

 
## 2. Collecte des symptômes

Pour résoudre ce problème, j'ai d'abord analysé les échanges entre le client et le serveur afin d'identifier l'origine de l'anomalie. J'ai utilisé plusieurs outils qui m'ont servi à trouver la source du bug.
<br>
<br>
Outil 1 : Commande ip a <br>
Avant d'effectuer les premières manipulations, je m'assure de l'obtention d'une adresse IP sur chaque client à l'aide de la commande ip a. La commande s'exécute sans problème et renvoie bien une adresse IP pour chaque machine cliente : 192.168.0.10 et 192.168.0.11.
<br>
<br>
Outil 2 : Commande links <br>
J'ai exécuté la commande links http://www.woodytoys.lab depuis la machine « direction ». Le résultat attendu était un code 200 OK suivi du téléchargement (ou de l'affichage) du fichier index.html. Malheureusement, le code obtenu était un 404 Not Found.

Interprétation : <br>
Le serveur est joignable car nous n'avons pas de « timeout », mais il ne trouve pas la ressource demandée. De plus, en me fiant à la description du bug, j'ai testé la commande links http://www.woodytoys.lab/index.html et celle-ci fonctionne sans problème. J'en déduis que le problème se situe au niveau de la gestion de l'index par défaut.
<br>
<br>
Outil 3 : Wireshark <br>
J'ai fait une capture des échanges réseau entre le client et le serveur. Le résultat attendu était un échange composé d'une requête GET et d'une réponse (code 200). Le résultat obtenu est un handshake TCP réussi (SYN, SYN-ACK, ACK), suivi d'une requête HTTP GET et d'une réponse 404 Not Found.
<br>
<br>
Interprétation : La couche réseau est hors de cause dans notre situation, car le serveur reçoit bien la requête et est capable de retourner une réponse. Le problème se situe donc au niveau de la couche applicative (configuration du serveur Web).
<br>
<br>
<img width="1601" height="322" alt="2-capture-wrs" src="https://github.com/user-attachments/assets/fdfac52e-908e-48ea-9d73-9059028693d4" />

## 3. Identification et description du problème 

Hypothèse :<br> 
Je sais que le fichier index.html existe et qu'il est accessible manuellement. Je suppose donc que le problème provient de la gestion de la racine du site, puisque celle-ci renvoie une erreur 404. Après recherches, je pense que le bug est dû à une mauvaise configuration de la directive d'indexation du serveur Apache. Cela expliquerait pourquoi, lors d'une requête vers la racine (/), le serveur ne parvient pas à localiser le fichier index.html.
<br>
<br>
Vérification de l'hypothèse : <br>
Pour vérifier mon hypothèse, j'inspecte le fichier de configuration /etc/apache2/sites-enabled/www-woodytoys-lab.conf. Dans ce fichier, je trouve une anomalie qui pourrait être la source de notre bug : la directive DirectoryIndex est suivie de home.html, alors que nous souhaitons charger la page index.html. Comme le fichier index.html n'est pas répertorié dans la configuration de l'index, il est normal de recevoir une erreur 404 Not Found.
<br>
<br>
<img width="762" height="354" alt="3-conf" src="https://github.com/user-attachments/assets/dbe3b3e7-727c-4f70-9b53-32efe671f8a2" />


## 4. Proposition de solution 

Résolution : <br>
Pour résoudre ce problème, je vais modifier le fichier de configuration en lui indiquant le nom correct du fichier à charger par défaut.
<br>
<br>
J’utilise l'éditeur nano pour modifier le contenu du fichier /etc/apache2/sites-enabled/www-woodytoys-lab.conf. Une fois dans le fichier, je remplace home.html par index.html, puis je sauvegarde les modifications. Enfin, je redémarre le service Apache pour appliquer la nouvelle configuration avec la commande suivante : systemctl restart apache2
<br>
<br>
Validation : <br>
Je vérifie la résolution du bug en effectuant à nouveau la requête links http://www.woodytoys.lab depuis la machine cliente.
<br>
<br>
Le résultat est désormais positif : le serveur renvoie un code 200 OK et la page d'accueil s'affiche correctement. Le problème est résolu.
<br>
<br>
<img width="558" height="197" alt="4-fini" src="https://github.com/user-attachments/assets/0a39c190-3665-415b-935c-917e476b5cdd" />
<br>
<br>
<img width="1307" height="229" alt="5-capture" src="https://github.com/user-attachments/assets/56a33f24-1d8a-4737-b467-a857c16d9f02" />
