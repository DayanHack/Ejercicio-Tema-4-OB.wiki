public class Main {
    public static void main(String[] args) {
        Persona hombre = new Persona();
        hombre.setNombre("David");

        Persona años = new Persona();
        años.setEdad("37");

        Persona celular = new Persona();
        celular.setTelefono("3055555555");

        System.out.println(hombre.getNombre());
        System.out.println(años.getEdad());
        System.out.println(celular.getTelefono());
    }
}

class Persona {
    private String edad;
    private String nombre;
    private String telefono;

    public void setEdad(String edad) {
        this.edad = edad;
    }

    public String getEdad() {
        return this.edad;
    }

    public void setNombre(String nombre) {
        this.nombre = nombre ;
    }

    public String getNombre() {
        return this.nombre;
    }

    public void setTelefono(String telefono) {
        this.telefono = telefono;
    }

    public String getTelefono() {
        return this.telefono;
    }
}