# Analyse d'une retransmission TCP

## 1. Détails de la retransmission
- **Trame identifiée** : 79  
- **Adresse source** : `10.4.193.89`  
- **Adresse destination** : `17.248.236.65`  
- **Port source** : `50766`  
- **Port destination** : `443`  
- **Numéro SEQ** : `3045`  
- **Numéro ACK** : `4239`  
- **Longueur des données** : `31 bytes`

---

## 2. Détection de la retransmission
Une retransmission TCP survient lorsque :
- Le **numéro SEQ** est réémis (`3045` dans ce cas).  
- L'ACK attendu (`4239`) n’a pas évolué, indiquant que le récepteur n’a pas reçu certaines données.

---

## 3. Causes possibles
1. **Perte de paquets** dans le réseau.  
2. **Timeout TCP** lorsque l’ACK n’a pas été reçu à temps.  
3. **Congestion réseau** entraînant la suppression des paquets.

---

## 4. Capture annotée

![](https://github.com/mugino-poply/admin_trace_perso_couche_transport/blob/main/Capture%20d%E2%80%99e%CC%81cran%202024-12-16%20a%CC%80%2011.37.44.png)

**Commentaires** :
- La retransmission est détectée par le renvoi du numéro SEQ `3045`.  
- Le récepteur attend toujours les données, comme l'indique l'ACK `4239`.

---

## 5. Conclusion
La retransmission est une fonctionnalité essentielle de TCP pour garantir la **fiabilité** de la communication. Elle permet de renvoyer les paquets perdus ou non reconnus.
