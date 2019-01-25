Base

La méthode main permet d’exécuter les méthode auxiliaire entres autres.

public static void main(String[] <identificateur>) {...}

Les arguments sont utilisé au lancement d'une application et permettent de donner des valeur entre autres a certaine variable. L'exemple d'une bases de donnée est pris , ainsi pour me connecter a la base de donnée je doit entrée en argument mon login et mon mot de passe. par exemple ftp { ruben, 123456 }

un exemple

/* Déclaration de la classe principale de l’application */  
public class MaClasse { 

    /* Déclaration de la méthode point d’entrée de l’application*/ 
    public static void main(String[] args) {     
        /* Affichage des arguments de la ligne de commande */   
        for (int i = 0 ; i < args.length; i++){    
            System.out.println("Argument " +i + " = " + args[i]); 
        } 
    
        /* Conversion de deux arguments de la ligne de commande de 
        String vers int, puis addition des valeurs entières, et 
        affichage du résultat */ 
        int somme = Integer.parseInt(args[3]) + Integer.parseInt(args[4]); 
        System.out.println("Argument 3 + Argument 4 = " + somme); 
        } 
}

la ligne de commande exemple avec les arguments

            java MaClasse société NEEDEMAND "société NEEDEMAND" 2 5

