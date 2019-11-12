# Universidad Tecnica Particular de Loja 
# Nombre: Andres Jimenez
# Curso: "A"

next() solo lee hasta donde encuentra un espacio (hasta un espacio).

nextLine() lee todo incluyendo espacios (hasta un enter).

A continuación, los siguientes métodos pueden ser útiles para la lectura de datos simples:

Scanner lector = new Scanner(System.in);

String p1 = lector.next();//lee una cadena de texto

String p2 = lector.nextLine();//lee una cadena de texto hasta fin de linea

int n1 = lector.nextInt();//lee un numero entero

double n2 = lector.nextDouble();//lee un numero de tipo double

float n3 = lector.nextFloat();//lee un número de tipo flotante

## Ejemplos:

public class ScannerTest {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        int cases = sc.nextInt();
        String []str = new String[cases];
        for(int i=0;i<cases;i++){
            str[i]=sc.next();
        }
     }

}

 Scanner in = new Scanner(System.in);
    int t = in.nextInt();
    String[] s = new String[t];

    for (int i = 0; i < t; i++) {
        s[i] = in.next();
    }

Scanner in = new Scanner(System.in);
    int t = in.nextInt();
    String[] s = new String[t];

    for (int i = 0; i < t; i++) {
        s[i] = in.nextLine();
    }
## Bibliografias:
-https://javacodebasics.blogspot.com/2013/03/diferencia-entre-next-y-nextline-en-java.html
 
-https://rstopup.com/cual-es-la-diferencia-entre-next-y-nextline-metodos-de-escaner-de-clase.html