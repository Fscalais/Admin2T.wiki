# Troubleshooting WEB

Le problème que nous avons rencontrez est que nous avons essayez de travailler les tp 8/9/10 et le tp web en même temps et sur le même VPS.
Nous nous sommes rendus compte qu'il y avait un problème de port car nous utilisions les mêmes. Lorsque nous avons redémarer le DNS, plus rien ne marchait, nous avons donc chercher à savoir pourquoi.

![image](https://github.com/Fscalais/Admin2T/assets/127421223/69e68bb7-8339-492f-99db-44259bc768ff)  


Nous avons commencer par stopper tout les services et tout les containers.  


![image](https://github.com/Fscalais/Admin2T/assets/127421223/d40e0eab-25af-4246-a2a9-88929403a074)  


Sauf que la page nginx était toujours accessible donc un nginx était toujours up mais on ne savait pas ou. On s'est dit que c'était peut être sur l'autre vps que le nginx tournait et on s'est rendu compte que on n'y avait plus accès sauf qu'il était toujours up vu qu'on pouvait le ping.   


![image](https://github.com/Fscalais/Admin2T/assets/127421223/ee9c1466-4128-42ce-b541-c78ab70d7c8d)  

![image](https://github.com/Fscalais/Admin2T/assets/127421223/21c25567-6689-4386-9a0f-9e33d0817b37)  



![image](https://github.com/Fscalais/Admin2T/assets/127421223/35898d47-bcaf-4be3-aa0b-f4fce8cd9f34)  


Ce qui nous empêchait de relancer un nginx vu que un était déjà lancer. 
Nous avons donc chercher à voir ce qu'il y avait sur le port 80.   

![image](https://github.com/Fscalais/Admin2T/assets/127421223/74aa9022-a35a-4d08-9c0a-467eee35a828)  


Et nous avons vu qu'il y avait le serveur Nginx en écoute sur le port 80 mais pas le conteneur. 
Nous avons donc stop nginx et relancer en spécifiant le port et le conteneur c'est relancer normalement.
docker run -d -p 80:80 nginx  

![image](https://github.com/Fscalais/Admin2T/assets/127421223/38f8a762-c94e-4954-afb3-7411a8113cc1)  


