# Etape 1 : OCTOBRE 2016 - Proto pour salons

* **Base mobile** : fonctionnelle
* **Electronique** : filasse ou PCB chine
* **Archi** : FPGA avec MCU + Raspi avec bidules vision et linux
* **Recharge** : Pas en utilisation (remplacement de batterie et recharge offline)
* **Structure** : 
    * Roues + moyeux ? 
    * Bois peint + tubes alus (un peu plus gros que moi...) -> il faut que la cam soit présente ! (taille caractéristique pour se distinguer d'un roomba)
    * Structure porteuse octogonale + joues en MDF 3mm (pas porteuses, mais peuvent etre porteuses au besoin)... reflechir à où on peut du coup mettre des servo et autres trucs lourds
* **Branchement servo** (juste pour montrer qu'on peut facilement ajouter, pas forcément d'appli)
* **Editeur** + **compilo** EDGAR : 
    * Compiler du C avec des petites librairies (OpenCV, OpenMP, ...)
    * Editeur graphique ok 
    * Socket entre threads automatique (avec lien de type réseau)
    * Communication avec des websocket pour appli web
    * Déploiement ? 
        * sudo apt-get install marcel-build-essentials
        * Compilation (cross-compil)
        * scp des binaires sur la raspi
        * shell script côté raspi pour envoi sur serie au MCU
* **Apps** : 
    * WebApp HTML5 = Telecommande + debugger sur tablette/smartphone
* **Demo** :
    * **Navigation** : Ronde à l'odo + fusion recalibration par quelques PC visuelles (HoG + VLAT)
    * **Fixe** : Montre la programmation, la modularité, la recharge batterie, l'archi interne
    * **Servo** : pretexte, juste quelques peripheriques (_e.g._, bi-caméra ...)



# Etape 2 : 

- Servo (AX12 ? XL-320 ?)

# Etape 3 : Produit fini