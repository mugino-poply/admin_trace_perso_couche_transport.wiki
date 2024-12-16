# Analyse de la transmission UDP

## 1. Détails de la transmission UDP
- **Trame identifiée** : 49  
- **Adresse source** : `10.4.193.89`  
- **Adresse destination** : `10.4.207.255` (Broadcast)  
- **Port source** : `57621`  
- **Port destination** : `57621`  
- **Longueur des données** : `44 bytes`

---

## 2. En-tête UDP
- **Port source** : `57621`  
- **Port destination** : `57621`  
- **Longueur** : `44 bytes`  
- **Checksum** : `0x5f3c`  

---

## 3. Protocole au-dessus d'UDP
L'adresse destination `10.4.207.255` est une **adresse de diffusion (broadcast)**.  
Ce type de transmission est utilisé pour :
- La **découverte de services**.  
- Les communications ponctuelles sur le réseau local.

---

## 4. Capture annotée

![](https://github.com/mugino-poply/admin_trace_perso_couche_transport/blob/main/Capture%20d%E2%80%99e%CC%81cran%202024-12-16%20a%CC%80%2011.33.10.png)


**Commentaires** :
- Le paquet est envoyé à **tous les hôtes** du sous-réseau grâce à l’adresse de broadcast.  
- Le protocole UDP est utilisé car il ne nécessite pas de connexion fiable.

---

## 5. Conclusion
La transmission UDP utilise un **port dynamique** et diffuse les données aux appareils du réseau local.
