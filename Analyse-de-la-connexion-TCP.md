# Analyse de la connexion TCP

## 1. Détails de la connexion TCP
- **Trame identifiée** : 949  
- **Adresse source** : `10.4.193.89`  
- **Adresse destination** : `104.110.191.202`  
- **Port source** : `61698`  
- **Port destination** : `443` (HTTPS)  

---

## 2. Processus d'ouverture de connexion (3-Way Handshake)
Le **3-Way Handshake** se déroule en trois étapes :
1. **SYN** : La machine `10.4.193.89` envoie un paquet SYN pour initier la connexion.  
2. **SYN-ACK** : Le serveur `104.110.191.202` répond avec un SYN-ACK.  
3. **ACK** : La machine source confirme avec un ACK.

---

## 3. Analyse des numéros SEQ et ACK
Dans la trame **949** :
- **SEQ** : `545`  
- **ACK** : `296426`  

Ces numéros montrent la progression des données échangées :
- SEQ indique les octets envoyés.  
- ACK confirme la réception des données précédentes.

---

## 4. Fermeture de la connexion TCP
La connexion TCP se ferme via l'échange de paquets **FIN** et **ACK** pour indiquer la fin de la session.

---

## 5. Capture annotée
[Screenshot TCP](
![](https://github.com/mugino-poply/admin_trace_perso_couche_transport/blob/main/Capture%20d%E2%80%99e%CC%81cran%202024-12-16%20a%CC%80%2011.31.09.png)

**Commentaires** :
- Le paquet est un **ACK pur** (aucune donnée utilisateur).  
- Les numéros SEQ et ACK illustrent la fiabilité de l’échange TCP.

---

## 6. Protocole au-dessus de TCP
Le port `443` indique que la connexion utilise **HTTPS**, un protocole sécurisé fonctionnant au-dessus de TCP.
