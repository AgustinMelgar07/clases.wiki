import java.util.Scanner;

public class Main {

    public static void main(String[] args) {
	// write your code here
        OpcionesClientes adminClientes = new OpcionesClientes();
        // menu
        int opcion = 0;
        int opcion2 = 0;
        Scanner leer = new Scanner(System.in);
        do {
            System.out.println("opciones: ");
            System.out.println("1) Crear Cliente");
            System.out.println("2) Listar clientes");
            System.out.println("3) Buscar y listar datos completos de un cliente");
            System.out.println("4) Buscar y eliminar un cliente");
            System.out.println("5) Salir");
            System.out.print("Ingrese una opcion: ");
            opcion = leer.nextInt();
            //leer.nextLine();
            switch (opcion) {
                case 1:
                    //add Client
                    System.out.println("\n 1) Crear Cliente");
                    Cliente cliente = adminClientes.agregarCliente();
                    do {
                        System.out.println("Opciones: ");
                        System.out.println("1) Crear Cuenta");
                        System.out.println("2) Listar Cuentas");
                        System.out.println("3) Buscar y eliminar una Cuenta");
                        System.out.println("4) Salir");
                        System.out.print("Ingrese una opcion: ");
                        opcion2 = leer.nextInt();
                        //Cliente cliente = new Cliente(adminClientes.nombres,adminClientes.dnis);

                        System.out.println(adminClientes.nombres+adminClientes.dnis);
                        switch (opcion2){
                            case 1:
                                //add Client
                                cliente.agregarCuenta();
                                break;
                            case 2:
                                //list of clientes
                                System.out.println("\n 2) Listar Cuentas\"");
                                cliente.mostrarNombredeCuenta(cliente.nombreCuenta);
                                break;
                            case 3:
                                //delete a client
                                System.out.println("\n 3) Buscar y eliminar una Cuenta");
                                adminClientes.eliminarCliente();
                                break;
                            case 4:
                                //exit
                                System.out.println("\n 4) Salir");
                                break;
                            default:
                                System.out.println("\n Opcion incorrecta");
                                break;
                        }
                    } while (opcion2 != 4);

                    break;
                case 2:
                    //list of clientes
                    System.out.println("\n 2) Listar clientes");
                    adminClientes.listarClientes();
                    break;
                case 3:
                    //search a client
                    System.out.println("\n 3) Buscar por nombre y listar datos completos de un cliente");
                    adminClientes.buscarCliente();
                    break;
                case 4:
                    //delete a client
                    System.out.println("\n 4) Buscar y eliminar un cliente");
                    adminClientes.eliminarCliente();
                    break;
                case 5:
                    //exit
                    System.out.println("\n 5) Salir");
                    break;
                default:
                    System.out.println("\n Opcion incorrecta");
                    break;
            }
        } while (opcion != 5);
    }
}

import java.util.ArrayList;
import java.util.LinkedList;
import java.util.Scanner;

public class OpcionesClientes {
    private LinkedList<Cliente> clientes;
    public OpcionesClientes() {
        this.clientes = new LinkedList<>();
    }
    String nombres;
    int dnis;
    public Cliente agregarCliente() {
        Scanner leer = new Scanner(System.in);
        System.out.print("NOMBRE: ");
        String nombre = leer.nextLine();

        System.out.print("DNI:");
        int dni = leer.nextInt();

        Cliente cliente = new Cliente(nombre, dni);
        nombres= cliente.getNombre();
        dnis= cliente.getDni();
        this.clientes.add(cliente);

        return cliente;
    }

    public void listarClientes(){
        for (Cliente cliente1 : clientes) {
            System.out.println(cliente1.MostrarDatos());
        }
    }

    public void buscarCliente(){
        Scanner leer = new Scanner(System.in);
        System.out.print("NOMBRE: ");
        String nombreCliente = leer.nextLine();
        for (Cliente cliente1 : clientes) {
            if (cliente1.getNombre().equals(nombreCliente)) {
                System.out.println(cliente1.MostrarDatos());
                break;
            }
        }
    }

    public void eliminarCliente(){
        Scanner leer = new Scanner(System.in);
        System.out.print("NOMBRE: ");
        String nombreCliente1 = leer.nextLine();
        for (Cliente cliente1 : clientes) {
            if (cliente1.getNombre().equals(nombreCliente1)) {
                clientes.remove(cliente1);
                System.out.println("Cliente eliminado");
                break;
            }
        }
    }

import java.util.LinkedList;
import java.util.Scanner;

public class Cliente implements Datos{
    private String nombre;
    private int dni;
    private LinkedList<Cuenta> cuentas;
    public Cliente(String nombre, int dni) {
        this.nombre=nombre;
        this.dni=dni;
        this.cuentas = new LinkedList<>();
    }
    OpcionesClientes opcionesClientes;
    String nombreCuenta;

    //add Activo to the colection
    public void agregarCuenta(){
        Scanner leer2 = new Scanner(System.in);
        System.out.println("\n 1) Crear Cuenta");
        System.out.print("NOMBRE: ");
        String nombre = leer2.nextLine();
        nombreCuenta=nombre;
        System.out.print("TIPO: ");
        String tipo = leer2.nextLine();
        System.out.print("MONTO:");
        double monto = leer2.nextDouble();
        Cuenta cuenta= new Cuenta(nombre, tipo ,monto);
        this.cuentas.add(cuenta);
    }

    //search activos by name
    public Cuenta mostrarNombredeCuenta(String nombre){
        for (Cuenta cuenta : cuentas) {
            if(cuenta.getNombre().equals(nombre)){
                return cuenta;
            }
        }
        return null;
    }

    public String getNombre() {
        return nombre;
    }

    public int getDni() {
        return dni;
    }

    @Override
    public String MostrarDatos() {

        StringBuilder builder = new StringBuilder();

        builder.append("Cliente{" +
                "Nombre: " + getNombre() +
                ", DNI: " + getDni() +
                ", Activos: " + this.cuentas +
                '}');

        for (Cuenta cuenta : this.cuentas) {
            builder.append(cuenta.toString());
        }

        return builder.toString();

        /*
        return "Cliente{" +
                "Nombre: " + getNombre() +
                ", DNI: " + getDni() +
                ", Activos: " + this.cuentas +
                '}';
        */

    }

}
import java.util.LinkedList;

public class Cuenta{
    String nombre;
    private String tipo;
    private double monto;

    public Cuenta(String nombre,String tipo,double monto){
        this.nombre=nombre;
        this.tipo=tipo;
        this.monto=monto;
    }

    public String  getNombre() {
        return nombre;
    }

    public String MostrarDatos1() {
        return "Cuenta: {" +
                "Nombre: " +this.getNombre() +
                ", Monto: " + this.getMonto() +
                ", Tipo: " + this.getTipo()+
                '}';
    }


    public String getTipo() {
        return tipo;
    }

    public double getMonto() {
        return monto;
    }

    @Override
    public String toString(){
        return "Cuenta: {" +
                "Nombre: " +this.getNombre() +
                ", Monto: " + this.getMonto() +
                ", Tipo: " + this.getTipo()+
                '}';
    }

}public interface Datos {
    public String MostrarDatos();
}