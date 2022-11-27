import java.util.Scanner;

public class Main {

public static void main(String[] args) {
// write your code here
Grafo matriz = new Grafo(7);
        int seguir=0;
        int i,j;
Scanner n = new Scanner(System.in);
        do {
        System.out.println("A=1\n"
+"B=2\n"
+"C=3\n"
+"D=4\n"
+"E=5\n"
+"F=6\n");
System.out.println("ingrese la conexion que quiere realizar");
System.out.print("I");i=n.nextInt();
System.out.print("J");j=n.nextInt();
if (i<=6 && j!=6){
    matriz.agregar(i,j);
}
System.out.println("desea seguir? \n si su respuesta es precione cualquie numeo\n si es no pecione 0");
seguir=n.nextInt();
}while (seguir!=0);

System.out.println("desea eliminar una conexion? \n si su respuesta es precione cualquie numeo\n si es no pecione 0");
seguir=n.nextInt();
matriz.imprimir();
        if (seguir!=0){
            System.out.println("eliga la opcion a eliminar");
System.out.print("I");i=n.nextInt();
System.out.print("J");j=n.nextInt();
matriz.remover(i,j);
}



        System.out.println("\n\n");
matriz.imprimir();
matriz.caminos();
}
}
----------------------------------------
public class Grafo {

private String nombre;
    private int[][] matriz;
    int n;

    public Grafo(int n) {
this.n = n;
matriz = new int[this.n][this.n];
//se inicializa matriz en 0
for(int i=0; i< n; i++){
for(int j=0; j< n; j++){
matriz[i][j] = 0;
}
        }
    }

public void agregar(int i, int j){
if (matriz[i][j]==2){
            System.out.println("no se puede realizar esta conexion mas de dos veces");
        return;
}
matriz[i][j] += 1;
}

public void remover(int i, int j){
if(matriz[i][j]>0)
matriz[i][j] -= 1;
}

public void imprimir(){
for(int i=0; i< n; i++){
for(int j=0; j< n; j++){
                System.out.print( matriz[i][j] + "  " );
}
            System.out.println();
}
    }
public void caminos(){

for(int i=0; i< n; i++){
for(int j=0; j< n; j++){
if (matriz[i][j]!=0) {
                    System.out.print("Se recorrio los caminos" + i + "-->" + j + "\n");
}
            }

            System.out.println();
}
    }
}