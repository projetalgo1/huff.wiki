Introduction :


Le codage de Huffman est utilisé dans la compression de données c'est à dire la réduction de la taille des fichiers binaires.  

Ce codage a été inventé au début des années 50 par David Huffman. Originellement, il était utilisé pour compresser les fichiers  

textes mais il s'est depuis généralisé à tout type de fichiers (image, vidéo …).  



I) Qu’est ce que le codage de Huffman :


Le code ASCII permet de coder 256 caractères différents, chaque caractère est codé sur 8 bits. L'objectif du codage de Huffman
est de réduire le nombre de bits utilisés pour coder certains caractères afin de réduire la taille du fichier. 
Il faut tout d'abord calculer les fréquences d'apparition des différents caractères. Ainsi, les caractères les plus fréquents 
seront codés sur moins de bits que les caractères avec les plus petites fréquences d'apparition.
Le codage de Huffman va donc permettre de réduire la taille du fichier codé. 


Testons sur un exemple : 
Si on considère un fichier texte qui contient 500 fois la lettre e et 5 fois la lettre z. 
En ASCII, le codage occuperait : 8*500+5*8=4040 bits.
Maintenant, supposons qu'une fois le codage de Huffman est réalisé, la lettre e sera codé par « 0 » et la lettre z 
par « 1010001101 ».
Donc en utilisant le codage de Huffman, le codage occuperait : 1*500+10*5=550 bits.
On constate effectivement que la taille du fichier codé est beaucoup plus petite en utilisant le codage de Huffman et 
cela même si l'un des caractères peut être codé avec plus de 8 bits. 


1. Huffman Classique:
La version classique du codage d’Huffman consiste à lire une première fois le fichier à compresser. Les fréquences 
d’apparition de chaque lettre sont enregistrées dans un tableau. Puis l’arbre d’encodage est construit à partir de ce tableau. 
La construction se fait de façon à ce que les lettres apparaissant le moins se retrouve en bas de l’arbre et celles qui 
apparaissent le plus sr retrouvent plus haut dans l’arbre. 


2. Huffman adaptatif:
La version adaptative permet de construire l’arbre et le tableau de fréquences “à la volée”. On lit le fichier au fur 
et à mesure et en même temps, on mets l’arbre et le tableau de fréquences à jour.Ce qui constitue un avantage pour cette version.


II) Arbre et arbre de Huffman: 
Pour représenter un arbre de Huffman, on utilise un arbre binaire. 
Un arbre binaire est constitué d’une racine, de noeuds internes et de feuilles. Chaque noeud interne possède au maximum deux 
fils et chaque feuille possède un unique père. Les branches permettent de relier un père à ses fils. 
Dans le cas de l'arbre de Huffman, les caractères se trouvent uniquement sur des feuilles. Les caractères avec le moins 
d'occurrences se trouvent en bas de l’arbre et les caractères plus fréquents se trouvent à des niveaux plus élevés. 
Une feuille est caractérisée par son poids et le poids d’un noeud correspond à la somme des poids de ses fils.
Ici, les branches portent 1 ou 0 qui correspond à un morceau de code binaire. Le code binaire d’un caractères correspond 
donc à tous les bits rencontrés sur les branches pour atteindre le caractère mis côte à côte.
Particularité de l’arbre de Huffman: L’arbre est construit à la volée. Il est donc en modification permanente et 
la structure de l’arbre est amenée à changer sans cesse. 
Voici un exemple d'arbre construit à la volé : http://www.noelshack.com/2016-49-1481129494-arbre1.png



III) Comment construire un arbre de Huffman adaptatif:


L’arbre de Huffman doit respecter 2 règles : 
-les caractère possédant une plus grande fréquence d’apparition sont codé sur moins de bits et sont donc plus hauts.
-respecter l’ordre de Gallager.
La version adaptative permet de créer cet arbre pendant le codage (ou décodage), et non après avoir parcouru le texte 
une première fois.
Chaque feuille est caractérisée par un poid qui correspond au nombre d'occurrence du caractère inscrit dans celle-ci.
Chaque noeud octroie un bit à ses fils. Pour la suite on décide que le fils gauche prendra le bit 0 et le fils droit le bit 1. 
Chaque noeud possède un poids qui est égale à la somme des poids de ses fils.
L’arbre doit aussi respecter l’ordre de Gallager, celui-ci dit qu’il faut que les poids des noeuds et des feuilles soit rangés
dans un ordre décroissant de haut en bas (ie : le poid d’un noeud est supérieur ou égal à celui de ses fils) de et de gauche à
droite (sur un même niveau).
 
L’arbre, lorsqu’il est vide, possède un(e) noeud/feuille de poid 0 et représente le caractère inconnu. 
Lorsque l’on va parcourir le texte il suffira de déterminer l’absence ou la présence du caractère que l’on rencontre. 
S’il est présent dans l’arbre on incrémente la feuille associée et on met à jour l’arbre, sinon le caractère inconnu
devient un noeud dont le fils gauche est le caractère rencontré et le fils droit est le caractère inconnu. 
On doit donc modifier l'arbre en conséquence.

Pseudo-code de la modification de l'arbre:

    Modifier_arbre(caractere, arbre)
            Si (le caractere existe dans l'arbre)
                  on augemente le poids de la feuille du caractere et on met à jour l'arbre
            Sinon
                  la feuille de caractere inconnu est remplacé par un sous-arbre. Ce sous-arbre est sous la forme suivante:
                       - son fils droit est la feuille de caractère inconnu.
                       - son fils gauche est le nouveau caractere.
            Fin_si:
    Fin Modifier_arbre

Notre arbre doit ensuite être mis à jour. Lorsqu’on parle de mettre à jour l’arbre, on sous entend le modifier afin qu’il respecte l’ordre de Gallager. 
L’ordre de Gallager ordonne de façon décroissante les poids de notre arbre, on obtient ainsi une file dont le 
premier terme est le caractère dont le poid est le plus élevé et dont le dernier terme est le caractère inconnu. 
La mise à jour est simple lorsqu’une feuille ou un noeud est incrémenté et qu’il (elle) perturbe l’ordre de Gallager,
on l’échange avec le premier terme de la file (constitué par l’ordre de Gallager) dont le poid est équivalent à 
notre noeud/feuille AVANT l’incrémentation. On remonte ainsi l’arbre afin qu’il soit à jour.

Pseudo-code de la mise à jour de l'arbre:

    Mettre_à_jour_arbre (arbre A)

               arbre auxiliaire

               Tant que arbre n'est pas a racine

                       on recherche l'arbre auxiliaire tel que auxiliaire soit le premier arbre ayant le même poids que arbre d'apèrs l'ordre de Gallager
                   
                       Si auxiliaire n'est ni le père de arbre ni égal à arbre
                                     on échange arbre et auxiliaire
                                     oon échange arbre et auxiliaire dans l'ordre de Gallager
                       Fin Si
 
                       on incrémente le poids de arbre
                       arbre=pere(arbre) //on remonte d'un niveau dans l'abre
               Fin Tant Que

               on incrémente le poids de la racine //quand on sort du while on est arrivée à la racine 
    Fin Mettre_à_jour_arbre




IV) Encodage et décodage

1. Encodage

On va commencer par l’encodage. 
Lors de celui-ci nous lisons le fichier à encoder caractère par caractère. Lorsque l’on rencontre un caractère 
qui n’est pas présent dans l’arbre (c’est le cas du premier par exemple…), on écrit le code binaire correspondant 
au caractère inconnu suivi du code ASCII du caractère rencontré dans un second fichier, appelé fichier encodé. 
On finit bien sûr par mettre à jour l’arbre (respect de l’ordre de Gallager).
Dans le cas où le caractère rencontré est déjà dans l’arbre : on met à jour l’arbre en incrémentant 
le poid de la feuille associée.

2.Décodage:

Passons maintenant au décodage.
De la même façon que pour l’encodage, nous devons lire le fichier encodé bit par bit. 
A partir de là nous distinguons deux cas :
→  les bits lus correspondent au code du caractère inconnu 
→  les bits lus correspondent à un caractère présent dans l’arbre.


Nous rappelons que l’arbre est “vide”, car dans un soucis d’optimisation, il est créé à la volé. 


Lorsque les bits correspondent au code du caractère inconnu, nous lisons les 8 bits qui suivent, 
correspondant au code ASCII du caractère rencontré. Nous l’écrivons ainsi dans un fichier, appelé fichier décodé.
Dans le deuxième cas on écrit le caractère, reconnu dans l’arbre, dans le fichier encodé. 


Après cela, nous devons mettre à jour l’arbre avec le caractère rencontré.



3.Exemple d'encodage puis décodage:

On va illustrer nos propos grâce à un exemple simple :


Nous allons encoder et décoder le message “ABBACD”.
Notons, pour commencer, les codes ASCII des quatres caractères :
A → 0000 1010  
B → 0000 1011  
C → 0000 1100  
D → 0000 1101


Initialement : 
Notre fichier encodé est vide :   FE = “ ”
Notre arbre est constitué du caractère inconnu uniquement (ARBRE 1)
Les adresses comportant les dessins des arbres : 
http://www.noelshack.com/2016-49-1481129494-arbre2.png  
http://www.noelshack.com/2016-49-1481129712-arbre3.png

Nous rencontrons le caractère A, qui n’est pas présent dans l’arbre, on écrit alors le code du caractère inconnu 
suivi du code ASCII de A (que l’on écrira en rouge ici) dans notre fichier encodé :  FE = “000001010”


L’arbre possède maintenant 2 caractères : le caractère inconnu , et le caractère A.


ARBRE 2




Nous rencontrons le caractère B, qui n’est pas présent dans l’arbre, on écrit donc le code du caractère inconnu
suivi du code ASCII de B dans notre fichier encodé : FE = “000001010100001011”


ARBRE 3


Nous rencontrons de nouveau le caractère B, qui cette fois est présent dans l’arbre. Nous écrivons donc son code 
binaire dans l’arbre.
FE = “00000101010000101110”


ARBRE 4


Nous rencontrons le caractère A, présent dans l’arbre. Nous écrivons son code binaire dans l’arbre.
FE = “0000010101000010111010”


ARBRE 5


Nous rencontrons le caractère C, qui n’est pas présent dans l’arbre, on écrit le code binaire du caractère
inconnu suivi du code ASCII de C dans le fichier encodé : FE = “00000101010000101110101100001100”




ARBRE 6


Nous rencontrons le caractère D, qui n’est pas présent dans l’arbre, on écrit le code binaire du caractère 
inconnu suivi du code ASCII de D dans le fichier encodé : FE = “0000010101000010111010110000110001100001101”


ARBRE 7

Nous avons donc encodé tout le message. Il faut généraliser cet algorithme afin de pouvoir l'utiliser.

Pseudo-code de l'encodage:

    encodage(fichier_source):
        variables: caractere, fichier_encodé;
   
        Tant que (nous ne sommes pas au bout du fichier_source):
            caractere = prochain caractere du fichier source
 
            Si le caractere est présent dans l'arbre de Huffman déjà codé
            alors: on écrit le code du caractère dans l'arbre dans le fichier_encodé
            sinon: on écrit le code du caractère  inconnu dans le fichier_encodé
                   puis on écrit le code original du caractère dans le fichier_encodé

            on modifie l'abre avec le caractere.
        Fin tant que
    Fin encodage
     
Nous allons à présent décoder le fichier encodé. Lors du codage nous avons obtenu la chaîne suivante:
   FE = “0000010101000010111010110000110001100001101”

Nous allons au fur et à mesure du décodage reconstruire l'arbre. 
Pour cela, nous allons utiliser les mêmes arbres intermédiaires que pour l'encodage.

On commence avec un arbre vide et un fichier décodé FD vide. 

On lit le bit "0" qui correspond au caractère inconnu. Cela signifie que l'on n'a jamais rencontré de caractère et que nous devons donc lire le code ASCII.    
   FE = “0|000010101000010111010110000110001100001101”  
On lit donc les 8 prochains bits.    
   FE = “0|00001010|1000010111010110000110001100001101”    
Le code lu "00001010" correspond au code ASCII du caractère a (cf. plus haut). Donc on ajoute "a" dans l'arbre et on l'écrit dans le fichier décodé (arbre 2).  
   FD = "a"  

On lit le caractère suivant qui est un "1".  
   FE = “0|00001010|1|000010111010110000110001100001101”  
Ceci correspond au code du caractère inconnu. On lit donc les 8 bits qui suivent.  
   FE = “0|00001010|1|00001011|1010110000110001100001101”  
Le code lu "00001011" correspond au code ASCII du caractère b. Donc on ajoute "b" dans l'arbre et on l'écrit dans le fichier décodé (arbre 3).   
   FD = "ab"  

On lit "10" qui correspond à "b" dans notre arbre 3.   
   FE = “0|00001010|1|00001011|10|10110000110001100001101”  
   FD = "abb"  

On met à jour l'abre (arbre 4).  

On lit "10" qui correspond à "a" dans notre arbre 4.   
   FE = “0|00001010|1|00001011|10|10|110000110001100001101”  
   FD = "abba"  

On lit le caractère suivant qui est un "11".  
   FE = “0|00001010|1|00001011|10|10|11|0000110001100001101”  
Ceci correspond au code du caractère inconnu. On lit donc les 8 bits qui suivent.  
   FE = “0|00001010|1|00001011|10|10|11|00001100|01100001101”  
Le code lu "00001100" correspond au code ASCII du caractère c. Donc on ajoute "c" dans l'arbre et on l'écrit dans le fichier décodé (arbre 6).   
   FD = "abbac"  

On lit le caractère suivant qui est un "011".  
   FE = “0|00001010|1|00001011|10|10|11|00001100|011|00001101”  
Ceci correspond au code du caractère inconnu. On lit donc les 8 bits qui suivent.  
   FE = “0|00001010|1|00001011|10|10|11|00001100|011|00001101”  
Le code lu "00001101" correspond au code ASCII du caractère d. Donc on ajoute "d" dans l'arbre et on l'écrit dans le fichier décodé (arbre 7).   
   FD = "abbacd"  
Ainsi, une fois le décodage fini on retombe bien sur la chaîne de caractères que l'on avait encodé.    

    Pseudo-code décodage:
        decodage(fichier_encode):
            variable caractere, fichier_decode;
            caractere=''

            Tant que (on n'est pas à la fin du fichier_encodé):

                Tant que (caractere ne correspond pas à un code connu de l'arbre):

                    caractere = caractere + prochain bit du fichier_encode

                Fin Tant Que

                Si caractere = caractere inconnu alors
                    
                    caractere = 8 prochains bits dans fichier_encode
                    on écrit caractere dans fichier_decode

                Sinon

                    on écrit caractere dans fichier_decode

                Fin Si

                Modifier_arbre(caractere,arbre);

             Fin Tant que

        Fin decodage
                    

V)Structures de données utilisées:

1) Structure de l'arbre:
Nous allons utiliser une structure arbre.

    typedef struct arbre{


      int feuille;

      int poids;

      unsigned int caractere;

      int ordre_gal;

      struct arbre *fg;

      struct arbre *fd;

      struct arbre *pere;

    }arbre, *tpa; 


Le champ feuille est un entier qui sera égal à zéro si l'élément est un noeud ou à 1 s'il s'agit d'une feuille.
Le champ poids est un entier qui correspond au poids d'un élément. S'il s'agit d'un noeud le poids sera la somme du poids des feuilles.
Le champ caractère va correspondre au code associé à un caractère.
Le champ ordre_gal est un entier qui correspond à l'ordre de gallager de l'élément.
Le champ fg est un pointeur sur une structure de type arbre qui correspond au fils gauche d'un noeud. Ce champ sera null si l'élément est une feuille.
Le champ fd est un pointeur sur une structure de type arbre qui correspond au fils droit d'un noeud. Ce champ sera null si l'élément est une feuille.
Le champ pere est un pointeur sur le père de l'élément. Ce champ sera vide uniquement pour la racine de l'arbre.
tpa est un pointeur sur arbre.
Notre structure porte le nom "arbre" et nous définissons également un pointeur sur la structure "arbre" nommé "tpa".
Certaines fonctions sont associées aux arbres. 
    
2.Recherche d'un caractère dans l'arbre:

   Afin d'implémenter l'algorithme, nous avons besoin de rechercher un caractère dans l'arbre. Pour cela nous allons utiliser un tableau. Ce tableau va contenir des pointeurs vers les caractères. 
Il y a 256 codes de caratères possibles car on utilise 8 bits.Les cases du tableau contenant les 256 codes seront numérotées de 0 à 255. Il nous faut également un pointeur vers le caractère inconnu et vers le caractère de fin de fichier. La case 256 contiendra le pointeur vers la feuille de caractère inconnu et la case 257 contiendra un pointeur vers le caractère de fin de fichier. Au fur et à mesure de la construction de l'arbre nous remplirons le tableau.

Nous avons également pensé à la possibilité d'utiliser des listes cependant, l'implémentation d'une telle structure de données serait trop compliquée.

Pseudo code de la recherche d'un caractère dans le tableau:

    Recherche_caractère(caractère, tableau):

        variables: présent, ptr;

        Si tableau[caractere] vide alors

            present=faux

            ptr=vide

        Sinon

            present=vrai

            ptr=tableau[caractere]

        Fin Si

    FIn Recherche_caractère:

3.Ordre de Gallager:

Lors de la mise à jour de l'arbre, nous allons également devoir manipuler les ordres de Gallager des caractères. Des tableaux nous semblent être la solution la plus adaptée aux problèmes.
Il va nous falloir deux tableaux. Le premier tableau va associer le pointeur sur chaque sous arbre avec son ordre de Gallager. Le second tableau va associer le poids de chaque sous arbre avec son ordre de Gallager.
Les ordres de Gallager correspondront aux indices du tableau. Nous allons calculer le nombre d'odres de Gallager maximal qu'on puisse avoir afin de déterminer la dimension de nos tableaux.
L'odre de Gallager est associé à chaque élément de l'arbre. Chaque feuille et chaque noeud dispose de son ordre de Gallager. On peut donc avoir au maximum autant d'ordres de Gallager différents que d'éléments existants dans l'arbre. 
Comme mentionné précédemment, on peut obtenir au maximum 256 caractères soit 256 feuilles auxquelles s'ajoutent la feuille de caractère inconnu et la feuille de fin de fichier. On a donc 258 feuilles maximum. On en déduit que le nombre de noeuds dans l'arbre sera au maximum de 257. Il y aura donc au plus 515 éléments dans l'arbre soit 515 ordres de Gallager possibles. Notre tableau aura donc 515 colonnes. (Il faudra prêter attention au décalge entre ordre et indice du tableau étant donné que les indices du tableau commence à 0).

Pseudo code de la recherche d'un ordre de Gallager:

    recherche_ordre(arbre,ordre):

          variables: poids,i ;

          poids=tableau[ordre-1] (on récupère le poids de l'arbre en paramètres)

          i=ordre-2 (on se place à la position du sous-arbre juste avant l'arbre en paramètre)

          Tant que (poids=tableau[i]) (tant que les éléments du tableau ont le même poids que l'arbre en paramètre)

               i--;   (on recule dans le tableau)

          Fin Tant que

          i=i+1 ; (quand on sort du tant que l'élément du tableau sur lequel on est n'a plus le même poids que l'arbre en paramètre on incrémente l'indice du tableau afin de se positionner sur le premier élément ayant le même poids que l'arbre passé en paramètre)

           on retourne le lien vers cet élément (on trouvera ce lien dans le second tableau)

    Fin rechercher_ordre

4.Buffer:

Lors de l'encodage d'un fichier, nous allons coder un fichier texte en un fichier binaire et vice-versa pour le décodage. On ne peut écrire (pour le codage) et lire (pour le décodage) que des paquets de 8 bits. Cependant, lorsqu'on code ou décode un fichier nous allons être amener à lire bit à bit. Nous allons donc mettre en place un buffer. Le buffer va nous permettre de stocker les bits que l'on écrit ou lit temporairement avant de les transférer vers le fichier. 
Les opérateurs logiques tels que le "et" logique, le "ou" logique ou les décalage à droite ou à gauche, vont nous permettre de manipuler les bits de façon individuels. 

VI) Gestion des fichiers:

Pour ce qui est des fichers, nous allons utiliser la compilation séparée. Nous disposerons donc de différents modules.
A chaque fichier .c sera associé un fichier .h. Les fichiers .c contiennent toutes les fonctions codées en C et les fichiers .h contiennent tous les prototypes des fonctions présentes dans le fichier c ainsi que les macros utilisées. Chaque couple de fichiers .c et .h rend un exécutable en .o lorsqu'ils sont compilés. Etant donné que nous disposerons d'un certain nombre de modules différents nous allons recourir à un makefile afin de compiler tous les modules simultanément et de fournir un seul exécutable global. 

VII) Tests du code:

Comme mentionné précédemment nous avons utilisé une organisation modulaire. Nous avons défini les fonctions dont nous aurons besoin dans chaque fichier et les dépendances entre chaque fichier. Nous avons travaillé en équipe sur ces modules. Nous avons fait en sorte de nous répartir les fonctions à coder avant de rassembler nos fichiers.

Nous avons également effectué des tests sur les fonctions afin de vérifier la correction de la fonction.

Une fois les fonctions du module "arbre" terminées nous les avons testées. Pour cela, nous avons construit des arbres sur papier et à l'aide d'une fonction qui nous permettait d'imprimer l'arbre, nous avons imprimé l'arbre rendu par nos fonctions puis nous avons comparé les arbres obtenus. Nous nous sommes aperçus ainsi de certaines erreurs que nous avons corrigées. Pour corriger ces erreurs nous avons testé notre code en insérant des "printf" afin de voir les parties qui n'étaient pas fonctionnelles. 

Nous avons fait des tests similaires pour tous les autres modules. 

VIII) Tests d'efficacité:

Afin de tester l'efficacité de notre algorithme de compression, nous avons réalisé des tests sur différents fichiers afin de calculer le taux de compression. 

          Format du fichier          Taille initiale       Taille finale       Taux de compression
              .txt                        9035                 5161                 42.9%
              .txt                       59 464               33 985                42.9%
              .txt                       892 437              507 434               43.2%
              .c                          996                   730                 26.7%
              .pdf                      2 389 215            2 340 723               2.1%
              .ods                       71 089               71 387                -0.4% 

On constate que le taux de compression est relatif au format du fichier. Le meilleur taux de compression est obtenu pour les fichiers texte. On obtient une compression assez bonne pour un fichier .c. Pour un fichier pdf, le taux de compression est très faible. Enfin, pour un fichier de type ods la compression n'est pas efficace. En effet, la taille est augmentée. 

IX) Bilan et auto-critique:

La réalisation de ce projet a été très enrichissante pour nous d'un point de vue technique et organisationnel. 
En effet, notre code est écrit en langage C. Ceci nous a permis de développer nos compétences en algorithmique de façon générale et en programmation en langage C plus précisément. Nous avons également pour la première fois utilisé la programmation modulaire. 

Ce projet, qui était notre premier projet en informatique, nous as permis d'acquérir des compétences en terme d'organisation. En effet, nous avons dû organiser au mieux notre planning et nous répartir les tâches de façon efficace afin de terminer dans les délais. Nous avons réalisé une analyse préliminaire avant de commencer le code. Ceci nous as permis d'avoir les grandes lignes de notre projet déjà fixées avant de passer à l'implémentation. Nous avons pris conscience de l'importance de cette étape afin de nous éviter des pertes de temps par la suite. 

Enfin ce projet, nous aura également permis de découvrir un nouvel outil qui est la plateforme github. Cet outil s'est avéré très utile afin de rendre plus simples et efficaces les échanges avec le professeur qui nous encadrait. De plus, cet outil nous sera utile par ailleurs lors de la réalisation d'autres projets. 


La dynamique du binôme a été bonne dans l'ensemble. Nous nous sommes répartis les tâches de façon équitable. La communication entre nous s'est bien faite de telle sorte que même en avançant séparemment chacun était tenu au courant de l'avancement de l'autre. Chacun de nous deux a pu exprimer son avis et nous avons géré correctement nos divergeances de points de vue. Nous avons mis à profit toutes les heures réservées au projet et nous avons également travaillé en dehors des heures de projet.

Comme mentionné précédemment,nous avons effectué des tests pour nos fonctions. Cependant, nous regrettons le fait de ne pas avoir assez testé certaines fonctions qui ont posé problème par la suite et qu'il aurait donc été plus judicieux de mieux les tester avant. 

De façon générale, nous considérons notre premier projet comme une réussite étant donné qu'il nous a énormément apporté. 
