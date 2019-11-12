## next()

next() solo lee hasta donde hay un espacio

nextLine() te lee incluyendo espacios

### Ejemplo

A continuación, los siguientes métodos pueden ser útiles para la lectura de datos simples:
Scanner lector = new Scanner(System.in);

String p1 = lector.next();                 //lee una cadena de texto

String p2 = lector.nextLine();            //lee una cadena de texto hasta fin de linea

int n1 = lector.nextInt();               //lee un numero entero

double n2 = lector.nextDouble();        //lee un numero de tipo double

float n3 = lector.nextFloat();         //lee un número de tipo flotante

