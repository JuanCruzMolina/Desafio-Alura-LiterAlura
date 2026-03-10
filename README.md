# LiterAlura 📚✨

LiterAlura es una aplicación de consola para consultar y gestionar libros de dominio público en varios idiomas. Desarrollada en Java con Spring Boot y PostgreSQL, se conecta a la API de [Gutendex](https://gutendex.com/) para obtener información sobre libros del Proyecto Gutenberg y almacenarla localmente.

Este proyecto forma parte del **Challenge One** del programa Alura ONE (Oracle Next Education).

---

## ✨ Características

- **Buscar libros** por nombre mediante la API de Gutendex
- **Consultar libros guardados** en la base de datos
- **Consultar autores** de los libros registrados
- **Filtrar autores por año** de nacimiento
- **Consultar libros por idioma** (inglés y español)

---

## 🛠️ Tecnologías utilizadas

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white)

---

## 📋 Requisitos previos

- **Java 17** o superior
- **Maven**
- **PostgreSQL** instalado y en ejecución
- **IntelliJ IDEA** (recomendado) o cualquier IDE con soporte para proyectos Maven/Spring Boot

---

## 🚀 Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/TU-USUARIO/LiterAlura.git
cd LiterAlura
```

### 2. Crear la base de datos en PostgreSQL

Antes de ejecutar la aplicación, debes crear la base de datos manualmente. Opciones:

**Con pgAdmin:**
- Clic derecho en **Databases** → **Create** → **Database...**
- Nombre: `literatura`
- Guardar

**Con SQL Shell (psql):**
```sql
CREATE DATABASE literatura;
```

**Desde la línea de comandos** (ajusta la ruta según tu instalación):
```bash
"C:\Program Files\PostgreSQL\16\bin\psql.exe" -U postgres -c "CREATE DATABASE literatura;"
```

### 3. Configurar `application.properties`

Edita el archivo `src/main/resources/application.properties` y configura la conexión a PostgreSQL:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/literatura
spring.datasource.username=TU_USUARIO
spring.datasource.password=TU_CONTRASEÑA
```

Reemplaza `TU_USUARIO` y `TU_CONTRASEÑA` con tus credenciales de PostgreSQL. Por defecto, el usuario suele ser `postgres`.

### 4. Ejecutar la aplicación

**Opción A - Con Maven (línea de comandos):**

```bash
./mvnw spring-boot:run
```

En Windows:
```bash
mvnw.cmd spring-boot:run
```

**Opción B - Con IntelliJ IDEA:**
- Abre el proyecto como proyecto Maven
- Ejecuta la clase `LiterAluraApplication` (clic derecho → Run)

---

## 📖 Uso

Al iniciar la aplicación, verás un menú con las siguientes opciones:

| Opción | Descripción |
|--------|-------------|
| 1 | Buscar un libro por nombre |
| 2 | Consultar todos los libros guardados |
| 3 | Consultar todos los autores registrados |
| 4 | Consultar autores a partir de un año específico |
| 5 | Consultar libros por idioma (inglés/español) |
| 0 | Salir |

Las tablas de la base de datos se crean automáticamente al ejecutar la aplicación gracias a `spring.jpa.hibernate.ddl-auto=update`.

---

## 📁 Estructura del proyecto

```
LiterAlura/
├── src/main/java/com/aluracursos/literalura/
│   ├── LiterAluraApplication.java    # Punto de entrada
│   ├── main/Main.java                # Lógica del menú y consola
│   ├── models/                       # Entidades (Libro, Author, etc.)
│   ├── repository/                   # Repositorios JPA
│   └── services/                     # Servicios (API, conversión de datos)
├── src/main/resources/
│   └── application.properties        # Configuración
└── pom.xml                           # Dependencias Maven
```

---

## 📜 Licencia

Este proyecto es de código abierto y está disponible bajo la licencia MIT.

---

## 🙏 Agradecimientos

- [Gutendex API](https://gutendex.com/) - API para libros del Proyecto Gutenberg
- [Alura ONE](https://www.aluracursos.com/one) - Oracle Next Education
- Proyecto basado en el repositorio de [IsaacCuautle/LiterAlura](https://github.com/IsaacCuautle/LiterAlura)
