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
Outil 1 : Links <br>
J'ai exécuté la commande links http://www.woodytoys.lab depuis la machine « direction ». Le résultat attendu était un code 200 OK suivi du téléchargement (ou de l'affichage) du fichier index.html. Malheureusement, le code obtenu était un 404 Not Found.

Interprétation : <br>
Le serveur est joignable car nous n'avons pas de « timeout », mais il ne trouve pas la ressource demandée. De plus, en me fiant à la description du bug, j'ai testé la commande links http://www.woodytoys.lab/index.html et celle-ci fonctionne sans problème. J'en déduis que le problème se situe au niveau de la gestion de l'index par défaut.
<br>
<br>
Outil 2 : Wireshark <br>
J'ai fait une capture des échanges réseau entre le client et le serveur. Le résultat attendu était un échange composé d'une requête GET et d'une réponse (code 200). Le résultat obtenu est un handshake TCP réussi (SYN, SYN-ACK, ACK), suivi d'une requête HTTP GET et d'une réponse 404 Not Found.
<br>
<br>
Interprétation : La couche réseau est hors de cause dans notre situation, car le serveur reçoit bien la requête et est capable de retourner une réponse. Le problème se situe donc au niveau de la couche applicative (configuration du serveur Web).
<br>
<br>
<img width="1601" height="322" alt="2-capture-wrs" src="https://github.com/user-attachments/assets/fdfac52e-908e-48ea-9d73-9059028693d4" />



Après la description du bug vient la phase d'enquête.  Vous devez récolter un maximum d'indices pour faire la lumière sur le problème rencontré.  Pour cela, à vous d'utiliser les bons outils ! 

Dans ce rapport, pour chaque outil utilisé : 

- Nommez-le
- Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres 
- Indiquez quel serait le résultat que vous obtiendriez en situation normale (= _output attendu_)
- Donnez l'_output obtenu_ (screenshot ou output textuel selon les circonstances)
- Indiquez ce que vous déduisez de cet output (comparaison output attendu/output obtenu + analyse) 

### Liste des outils :

Dans le cadre de ce cours, vous devez autant que possible utiliser systématiquement :
- Wireshark,
- netstat,
- les logs du/des services concernés 

Selon les cas, vous pourriez aussi utiliser : 
- ping, 
- traceroute, 
- ip a, 
- dig/nslookup, 
- affichage de fichiers systèmes, 
- nmap, ... 

Note : Au stade actuel, vous **ne devez toujours pas** aller **examiner les fichiers de configuration**. Ce sont vos déductions qui vous indiqueront où regarder dans les configs.  

## 3. Identification et description du problème 

Sur base de vos indices, vous devriez à présent arriver à comprendre le problème.  

1. Décrivez et expliquez, sur base d'une synthèse des indices récoltés et des conclusions que vous en avez tiré, une hypothèse expliquant le bug observé. Il doit y avoir un lien clair entre les indices et l'hypothèse.  


Exemple fictif et non technique :  
   * Mon "bug" est la disparition du chocolat de l'armoire à friandise alors qu'il y avait une tablette complète une heure plus tôt.   
   * J'investigue et récolte un indice : mon fils a du chocolat sur le visage
   * Hypothèse : mon fils a mangé le chocolat.  
Ici, le lien entre l'indice observé et l'hypothèse est assez évident. 


2. Votre hypothèse devrait vous indiquer une erreur probable dans les configurations.  Allez à présent vérifier dans les fichiers de configuration si elle est correcte.  

## 4. Proposition de solution 
Une fois le problème identifié, il faut le corriger.  

- Expliquez les changements effectués pour rétablir l'état attendu du système. 
- Validez votre résolution :
  * donnez les commandes à utiliser pour prouver que le bug est résolu. 
  * montrer une preuve (screenshot) que c'est bien le cas
