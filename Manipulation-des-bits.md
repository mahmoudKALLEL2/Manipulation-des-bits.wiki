### Welcome to the Manipulation-des-bits wiki!

## Les opérateurs de manipulation des bits

  Le langage C présente 6 opérateurs permettant la manipulation des bits qui sont les suivants:
* l’opérateur « et » : & ;
* l’opérateur « ou inclusif » : | ;
* l’opérateur « ou exclusif » : ^ ;
* l’opérateur de négation ou de complément : ~ ;
* l’opérateur de décalage à droite : >> ;
* l’opérateur de décalage à gauche : <<.

>> * Notez que tous ces opérateurs travaillent uniquement sur des entiers.
>> * L’opérateur « et » (&) donnera 1 si les deux bits de la paire sont à 1 ;
>> * L’opérateur « ou inclusif » (|) donnera 1 si au moins un des deux bits de la paire est à 1 ;
>> * L’opérateur « ou exclusif » (^) donnera 1 si un seul des deux bits de la paire est à 1.
>> * L’opérateur de négation ou de complément inverse les bits de son opérande (les uns deviennent des zéros et les zéros des uns).

* Les opérateurs de décalage:Ils décalent la valeur des bits d’un objet d’une certaine quantité, soit vers la gauche (c’est-à-dire vers le bit de poids fort), soit vers la droite (autrement dit, vers le bit de poids faible). 

* L’opérateur de décalage à gauche:  l’opération de décalage à gauche revient à calculer la valeur de l’expression a × 2^y.
  exemple: 
   a = 1 << 2 = 2^2 * 1 = 4
   b = 4 << 2 = 2^2 * 4 = 16;

* L’opérateur de décalage à droite: Techniquement, l’opération de décalage à droite revient à calculer la valeur de l’expression a / 2^y.


Opérateur combiné       Équivalent à

variable &= nombre       variable = variable & nombre

variable |= nombre       variable = variable | nombre

variable ^= nombre       variable = variable ^ nombre

variable <<= nombre      variable = variable << nombre

variable >>= nombre      variable = variable >> nombre

## Masques et champs de bits

* Les masques:









