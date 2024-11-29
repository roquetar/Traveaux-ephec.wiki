# Troubleshooting DNS 1

## Collecte des symptômes

### Test ping

On essaie de ping www.google.com pour tester l'accès au réseau extérieur avec : `ping www.google.com`

### Analyse du problème avec wireshark

![image](https://github.com/user-attachments/assets/482578dc-b4bc-4b99-8ebd-8f47b745b0c7)


Dans la capture de gauche (direction), nous constatons que la machine demande bien l'adresse au resolver. Mais le resolver renvoie un échec de la demande (_Refused A www.google.com_)<br/>
Par contre dans la capture de droite (routeur), rien ne se passe. Le problème viendrait donc probablement du resolver.

### Test dig

On effectue un dig pour identifier le problème avec plus de précision avec : `dig www.google.com`

![image](https://github.com/user-attachments/assets/6269a5a1-bbfb-4a9c-b6b0-064ead6f856a)

## Description du problème 

La réponse du dig affiche un **WARNING** pour la récursion. On va donc vérifier la récursion dans le fichier named.conf du resolver.

![image](https://github.com/user-attachments/assets/589ef7f0-2261-4d6e-bc76-bdbb9e8499a1)

On peut constater que l'adresse **192.168.1.0/24** n'est pas la bonne adresse ip.

## Proposition de solution 

On remplace **192.168.1.0/24** par **192.168.0.0/24** dans le fichier _named.conf_.<br/>
Après un reboot du resolver, on constate que le ping vers www.google.com fonctionne
![image](https://github.com/user-attachments/assets/0bb440ed-b5da-42ef-b605-539d83cf79bd)

# Troubleshooting DNS 2



