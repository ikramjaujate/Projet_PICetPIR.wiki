## Présentation du projet

Dans le cadre du cours d'électronique digitale, il nous est demandé de réaliser un circuit électronique sur une PCB contenant le PIC18F458.

### Introduction
En raison de la pandémie actuelle, il faudra développer une application qui compte le nombre de personnes présentes dans une zone (ou dans un magasin) avec capteur PIR. Les personnes rentrent par une porte et sortent par une autre, il faut donc compter le nombre de personnes à l'intérieur du magasin et afficher le nombre.

Dans le cas où le nombre dépasse la limite établie, alors une alarme sera déclencher.

### Contraintes 
Plusieurs contraintes ont été imposée et doivent être respectées.
<details>
<pre>
1. Pour le fonctionnement du PIC, il est nécéssaire d'écrire un programme en C.
2. Une interface graphique écrite en Python est nécéssaire.
3. Les composants du circuit son prédéfinis (voir [matériel])
4. Les afficheurs doivent afficher le nombre de personnes à l'intérieur du magasin.
5. La LED verte sera allumée tant que la limite n'est pas dépassé.
6. La LED rouge commencera à clignoter si la limite est dépassé (ALERTE)
7. L'interface Python doit communiquer avec le PIC via une interface RS232.
</pre>
</details>

### Matériel nécessaire
Pour ceci, nous utiliserons plusieurs composants électroniques : 
* PIC *__18F458__*.
* Deux afficheurs 7 segments à cathodes commune.
* Un crystal *__XTALS__*
* Plusieurs résistances *__EU__*.
* Un décodeur __4511__
* Une *__LED5MM__* rouge et une *__LED5MM__* verte .
* Des condensateurs.
* Un bouton poussoir *__10-XX__*.
* Deux capteurs PIR.
* Alimentation en 5V
