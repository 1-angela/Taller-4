# Taller-4
Factura
import javax.swing.*;
import java.awt.*;
import java.io.*;
import java.text.SimpleDateFormat;
import java.util.*;
import java.util.List;

public class factura4 {
    private static final String DATA_FILE = "facturas.dat";
    private static final String TXT_FILE = "facturas.txt";
    private List<Factura> facturas;

    public factura4() {
        facturas = cargarFacturas();
        crearInterfaz();
    }

    // ---------- CLASE ITEM ----------
    public static class Item implements Serializable {
        private static final long serialVersionUID = 1L;
        String descripcion;
        int cantidad;
        double precioUnitario;

        public Item(String descripcion, int cantidad, double precioUnitario) {
            this.descripcion = descripcion;
            this.cantidad = cantidad;
            this.precioUnitario = precioUnitario;
        }

        public double subtotal() {
            return cantidad * precioUnitario;
        }

        public String toString() {
            return String.format("%s | %d x %.2f = %.2f", descripcion, cantidad, precioUnitario, subtotal());
        }
    }

    // ---------- CLASE FACTURA ----------
    public static class Factura implements Serializable {
        private static final long serialVersionUID = 1L;
        String numero;
        String fecha;
        String cliente;
        String identificacion;
        List<Item> items = new ArrayList<>();

        public Factura(String numero, String fecha, String cliente, String identificacion) {
            this.numero = numero;
            this.fecha = fecha;
            this.cliente = cliente;
            this.identificacion = identificacion;
        }

        public double total() {
            return items.stream().mapToDouble(Item::subtotal).sum();
        }

        public String toString() {
            StringBuilder sb = new StringBuilder();
            sb.append("Factura: ").append(numero).append("\n");
            sb.append("Fecha: ").append(fecha).append("\n");
            sb.append("Cliente: ").append(cliente).append("\n");
            sb.append("ID: ").append(identificacion).append("\n");
            sb.append("Items:\n");
            for (Item it : items) {
                sb.append(" - ").append(it.toString()).append("\n");
            }
            sb.append("TOTAL: ").append(String.format("%.2f", total())).append("\n");
            return sb.toString();
        }
    }

    // ---------- INTERFAZ ----------
    private void crearInterfaz() {
        JFrame frame = new JFrame("Sistema de Facturación");
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setSize(400, 200);
        frame.setLayout(new GridLayout(3, 1));

        JButton btnRegistrar = new JButton("Registrar Factura");
        JButton btnConsultar = new JButton("Consultar Factura");
        JButton btnSalir = new JButton("Salir");

        frame.add(btnRegistrar);
        frame.add(btnConsultar);
        frame.add(btnSalir);

        btnRegistrar.addActionListener(e -> registrarFactura());
        btnConsultar.addActionListener(e -> consultarFactura());
        btnSalir.addActionListener(e -> {
            guardarFacturas();
            generarArchivoTxt();
            JOptionPane.showMessageDialog(frame, "Datos guardados en " + TXT_FILE);
            System.exit(0);
        });

        frame.setVisible(true);
    }

    // ---------- REGISTRAR ----------
    private void registrarFactura() {
        String numero = JOptionPane.showInputDialog("Número de factura:");
        if (numero == null || numero.trim().isEmpty()) return;
        if (buscarFactura(numero) != null) {
            JOptionPane.showMessageDialog(null, "Ya existe una factura con ese número.");
            return;
        }

        String fecha = JOptionPane.showInputDialog("Fecha (YYYY-MM-DD):");
        if (fecha == null || fecha.trim().isEmpty()) {
            fecha = new SimpleDateFormat("yyyy-MM-dd").format(new Date());
        }

        String cliente = JOptionPane.showInputDialog("Nombre del cliente:");
        if (cliente == null || cliente.trim().isEmpty()) return;

        String identificacion = JOptionPane.showInputDialog("Identificación (opcional):");

        Factura f = new Factura(numero, fecha, cliente, identificacion);

        while (true) {
            int opc = JOptionPane.showConfirmDialog(null, "¿Agregar ítem?", "Ítem", JOptionPane.YES_NO_OPTION);
            if (opc != JOptionPane.YES_OPTION) break;

            String desc = JOptionPane.showInputDialog("Descripción:");
            if (desc == null || desc.trim().isEmpty()) continue;

            int cant;
            try {
                cant = Integer.parseInt(JOptionPane.showInputDialog("Cantidad:"));
                if (cant <= 0) continue;
            } catch (Exception ex) {
                continue;
            }

            double precio;
            try {
                precio = Double.parseDouble(JOptionPane.showInputDialog("Precio unitario:").replace(',', '.'));
                if (precio < 0) continue;
            } catch (Exception ex) {
                continue;
            }

            f.items.add(new Item(desc, cant, precio));
        }

        facturas.add(f);
        guardarFacturas();
        generarArchivoTxt(); // actualiza el TXT 
        JOptionPane.showMessageDialog(null, "Factura registrada correctamente y guardada en " + TXT_FILE);
    }

    // ---------- CONSULTAR ----------
    private void consultarFactura() {
        String numero = JOptionPane.showInputDialog("Número de factura a consultar:");
        if (numero == null || numero.trim().isEmpty()) return;
        Factura f = buscarFactura(numero);
        if (f == null) {
            JOptionPane.showMessageDialog(null, "Factura no encontrada.");
        } else {
            JOptionPane.showMessageDialog(null, f.toString());
        }
    }

    // ---------- UTILIDADES ----------
    private Factura buscarFactura(String numero) {
        for (Factura f : facturas) {
            if (f.numero.equalsIgnoreCase(numero)) return f;
        }
        return null;
    }

    private void guardarFacturas() {
        try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream(DATA_FILE))) {
            oos.writeObject(facturas);
        } catch (IOException ex) {
            JOptionPane.showMessageDialog(null, "Error al guardar datos.");
        }
    }

    @SuppressWarnings("unchecked")
    private List<Factura> cargarFacturas() {
        File f = new File(DATA_FILE);
        if (!f.exists()) return new ArrayList<>();
        try (ObjectInputStream ois = new ObjectInputStream(new FileInputStream(f))) {
            Object obj = ois.readObject();
            if (obj instanceof List) return (List<Factura>) obj;
        } catch (Exception ex) {
            JOptionPane.showMessageDialog(null, "No se pudieron cargar las facturas guardadas.");
        }
        return new ArrayList<>();
    }

    private void generarArchivoTxt() {
        try (PrintWriter pw = new PrintWriter(new FileWriter(TXT_FILE))) {
            for (Factura f : facturas) {
                pw.println(f.toString());
                pw.println("---------------------------");
            }
        } catch (IOException ex) {
            JOptionPane.showMessageDialog(null, "Error al generar archivo TXT.");
        }
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(factura4::new);
    }
}
