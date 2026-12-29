# VANA 🌟

Aplicación web para registrar y dar seguimiento a hábitos.
## Capturas

### Incio
![Pantalla de incio](capturas vana/incicio.png)

### Inicio de sesión
![Pantalla para iniciar sesión](capturas vana/ingresar.png)

### Mis hábitos
![Registro y lista de hábitos](capturas vana/CRUD Habitos.png)

### Progreso
![Historial y avance de los hábitos](capturas vana/Historial.png)(capturas vana/Progreso.png)

## Funciones
- Registro e inicio de sesión
- Crear, consultar, editar y eliminar hábitos
- Frecuencia diaria, semanal, mensual, bimestral o trimestral
- Metas y porcentaje de avance
- Historial por día, semana y mes
- Reporte semanal
- Panel de administración de usuarios

## Tecnologías
- PHP (PDO)
- MySQL
- HTML, CSS y JavaScript

## Instalación local
1. Instala un entorno con Apache, PHP y MySQL (por ejemplo, XAMPP).
2. Dentro de `htdocs`, clona el proyecto en una carpeta llamada `vana`:
   ```bash
   git clone https://github.com/danielaorvzco/VANA.git vana
   ```
3. Importa `sql/vana.sql` desde phpMyAdmin.
4. Revisa las credenciales en `includes/conexion.php`.
5. Abre `http://localhost/vana/`.

## Uso
1. Crea una cuenta.
2. Registra un hábito con su frecuencia y meta.
3. Márcalo como realizado desde la página de inicio.
4. Consulta tu avance en la sección de progreso.

El reporte semanal se genera al abrir, con la sesión iniciada,
`home/habitos/generar_reporte.php`.

Para convertir una cuenta en administrador:
```sql
UPDATE usuario SET rol_id = 1 WHERE correo = 'tu_correo@ejemplo.com';
```

## Autora
Daniela Orozco Ledesma
