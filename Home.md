Welcome to the WikiJava wiki!




Java : méthode de conversion : concaténation:concaténer synthétiser : transformer l’algorythme en langage syntaxe : Syntax boucle = index  signature  = crochets {}  point-virgule ; parenthèse () opérateurs opération condition return : retourner une méthode par exemple

exceptions les erreur

public static void Example (parametre){

} reception d’information , de messages

Accessibilité  du programme = public, private, protected static ? = statique

fonction exemple : une fonction a toujours un parametre ? public static void Example (parametre){ public = classe public void = vide

} public static int Example (parametre){ // la fonction retourne un int et elle a ? en parametre

}

<> : chevrons

génerer un tableau :
Exemple : allouer des 100 cases String []tab= new string[100] ;

les tableaux

int [] tab = new int [5] ; int [] tab = {0,1,2,3 ,4} ; les indices vont varier de 0 à 4

tableau statique : Array la longueur du tableau est connu, on peut utiliser une boucle pour le rendre pseudo dynamique

tableau dynamique = Arraylist , on ne connaît pas la longueur du tableau elle est infini les Arraylist sont utilisé seulement pour les types évolué int pour integer pour les entiers n’est pas évolué double n’est pas évolué non plus String est un type évolué Qu’est ce qu’un type évolué envelopper / type enveloppe / Wrappers type objet qui vont encapsulé un type primitif il ny a pas de return dans le main

méthode parsint() ; convertir une chaine de caractere en entier

méthode indexOf () ; = chercher un element au niveau du tableau méthode contains() ; =verifier si un element est présent au niveau du tableau

tableau : stocker une séquence de valeur méthode size() ; : taille actuelle de mon tableau //type de tableau dynamique ArrayList= new ArrayList();

itérateur = Iterator
void = vide

un objet a des attributs et aussi des methodes

Enveloppeur / type primitif

un objet qui va encapsulé un type primitif avantage : on va pouvoir utiliser des méthodes sur ce type objet inconvénients : espace en mémoire → → → → → → → Char / char Integer / int exemple : System.out.println(Integer.) la liste de toutes les méthodes et les attributs sont affichés exemple : System.out.println(int.) rien n’apparait

Boolean / boolean Short / short Byte / byte

etc....

Objet :

méthode :

{ toUpperCase() ; toLowerCase() ; }

indexOf() ;

substring();= méthode un peu particulière. Index de départ et index de fin exemple : String other= tab[i].substring(1) ;

charAt() : permet de selectionner un caractere dans un String ou un int on peut utiliser une boucle for pour selectionner plusieurs caracteres

Math.random() :
