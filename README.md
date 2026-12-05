# Sistema de Alquiler de Bicicletas (con seguridad)

Proyecto en Java, aplicación de consola con ventanas emergentes para los errores.
Este README corresponde al **Taller N.º 3: Manejo de excepciones**.

## 1. Qué hace el sistema

Administra el alquiler de bicicletas de un negocio. Tras iniciar sesión (máximo 3 intentos) se puede:

| Opción | Función |
|---|---|
| 1 | Registrar un cliente (cédula, nombre, celular) |
| 2 | Ver el resumen de bicicletas disponibles (urbanas, eléctricas, de montaña) |
| 3 | Realizar un alquiler (cliente, bicicleta y horas de 1 a 8) |
| 4 | Devolver una bicicleta y generar la factura (con recargo si se pasa de las horas pactadas) |
| 5 | Ver las ganancias del día (solo usuario ADMIN) |
| 6 | Salir |

Usuarios de prueba: `admin` / `admin123` y `empleado` / `emp123`.

## 2. Archivos `.DAT`

Todavía no se usan. La persistencia con archivos `.DAT` corresponde al **Taller N.º 4**,
y esta sección se completará allí (qué archivos se crean y qué información guarda cada uno).

## 3. Estructura del proyecto

```
src/
  Main/Main.java                      menú, login y captura de excepciones
  Gestion/GestionNegocio.java         lógica del negocio (lanza las excepciones)
  Gestion/ClienteNoEncontradoException.java
  Gestion/BicicletaNoDisponibleException.java
  Gestion/HorasInvalidasException.java
  modelo/                             Cliente, Bicicletas (y sus hijas), Alquiler
  seguridad/                          GestorSeguridad (login y roles)
```

## 4. Excepciones del sistema

### Excepciones propias (creadas para las reglas del negocio)

| Excepción | Tipo | Dónde se lanza | Cuándo |
|---|---|---|---|
| `ClienteNoEncontradoException` | checked (`extends Exception`) | `GestionNegocio.buscarCliente` | La cédula no está registrada |
| `BicicletaNoDisponibleException` | checked (`extends Exception`) | `GestionNegocio.buscarBicicletaDisponible` | El código no existe o la bicicleta está ocupada |
| `HorasInvalidasException` | unchecked (`extends RuntimeException`) | `realizarAlquiler` y `procesarDevolucion` | Horas fuera de 1 a 8, o horas reales negativas |

Flujo real de una excepción propia: en la opción 3 el `Main` llama a `realizarAlquiler`, que
llama a `buscarCliente`. Si la cédula no existe se lanza `ClienteNoEncontradoException`, el método
la deja pasar con `throws`, y el `catch` del `Main` muestra el mensaje en un cuadro emergente.
Después el programa vuelve al menú sin cerrarse.

### Excepciones propias de Java usadas

| Excepción | Tipo | Dónde | Cuándo |
|---|---|---|---|
| `NumberFormatException` | unchecked | `Main` (menú y horas) | Se escriben letras donde se espera un número |
| `IllegalArgumentException` | unchecked | constructor de `Cliente` | Cédula, nombre o celular vacíos |
| `IllegalStateException` | unchecked | `procesarDevolucion` | Se devuelve una bicicleta sin alquiler activo |

### Estructuras utilizadas

- `try` / `catch`: en `Main`, alrededor de la lectura del menú y del `switch`.
- `throws`: en `buscarCliente`, `buscarBicicletaDisponible` y `realizarAlquiler`, que declaran
  la excepción checked sin resolverla; la resuelve quien las llama (`Main`).
- `finally`: en `Main`, alrededor del menú. Cierra la sesión y el `Scanner` siempre,
  incluso si ocurre un error inesperado.

### Mensajes al usuario

Todos los errores se muestran en un cuadro emergente (`JOptionPane`) con el método
`mostrarError` de `Main`. Cada mensaje dice qué ocurrió y qué debe hacer el usuario.

### Puntos donde no se usó una excepción, y por qué

- `ArithmeticException`: el sistema no realiza divisiones por valores del usuario.
- `NullPointerException`: se evita validando `null` antes de usar los datos (`buscarCliente`, `Cliente`).
- `IOException`: no hay lectura ni escritura de archivos todavía (Taller 4).

## 5. Conceptos

### Error y excepción
- **Error** (`java.lang.Error`): fallo grave de la máquina virtual, como `OutOfMemoryError` o
  `StackOverflowError`. El programa no puede ni debe intentar recuperarse.
- **Excepción** (`java.lang.Exception`): problema previsible durante la ejecución, como una
  entrada inválida. Se puede capturar y el programa continúa.

### Checked y unchecked
- **Checked** (heredan de `Exception`): el compilador obliga a capturarlas con `try-catch` o a
  declararlas con `throws`. Se usan para situaciones que pueden ocurrir aunque el código esté
  bien escrito. En este proyecto: `ClienteNoEncontradoException` y `BicicletaNoDisponibleException`.
- **Unchecked** (heredan de `RuntimeException`): el compilador no obliga a manejarlas. Suelen
  ser errores de validación o de programación. En este proyecto: `HorasInvalidasException`,
  `NumberFormatException`, `IllegalArgumentException` e `IllegalStateException`.

### Del sistema y personalizadas
- **Del sistema**: ya vienen en Java (`NumberFormatException`, `IllegalArgumentException`).
- **Personalizadas**: se crean para reglas propias del negocio (`ClienteNoEncontradoException`,
  `BicicletaNoDisponibleException`, `HorasInvalidasException`), con mensajes específicos.

## 6. Cómo ejecutar

1. Abrir el proyecto en NetBeans.
2. Ejecutar `Main/Main.java`.
3. Iniciar sesión con `admin` / `admin123`.
4. Para ver las excepciones: escribir letras en el menú, registrar un cliente con datos vacíos,
   alquilar con una cédula inexistente o con horas fuera de 1 a 8, o devolver una bicicleta que no está alquilada.

