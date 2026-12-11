

https://github.com/user-attachments/assets/91729f65-d08d-4d68-b4fd-159715add854

Cette séance a marqué une étape décisive dans l'avancement du projet ArmPick avec la finalisation complète du montage mécanique de la tour du bras robotisé. Pour pallier un problème de portée mécanique similaire à 
celui rencontré précédemment, nous avons réimprimé une pièce 3D modifiée en prolongeant son extrusion afin qu'elle atteigne correctement le bras du servomoteur. Lors de l'assemblage des articulations, nous avons 
également dû découper et ajuster la longueur de plusieurs vis afin d'éliminer tout frottement parasite et de garantir un mouvement fluide entre les différentes pièces mobiles. Une fois la structure mécanique achevée et 
rigidifiée, nous sommes passés à la partie électronique en réalisant le câblage complet des trois servomoteurs MG995 vers les broches PWM de l'Arduino (pins 9, 10 et 11), tout en mettant en place une alimentation 
externe dédiée de 5V 8A avec masse commune (GND) pour supporter les appels de courant sans surcharger la carte. Enfin, nous avons validé le bon fonctionnement de l'ensemble par une série de tests logiciels sous Arduino 
: chaque axe a d'abord été vérifié individuellement sur des plages d'angles réduites, avant d'exécuter avec succès un mouvement coordonné et simultané des trois moteurs, confirmant ainsi la cohérence mécanique et 
électrique du bras.

![Pièce_modifiée](./pièce1112.png)

![Circuit_automatique](./image.jpg)

![Robot](./akgaign.jpg)
