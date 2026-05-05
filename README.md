 Unidad 9 - PostContenido 2
 Implementación de mecanismos de seguridad en Spring Boot

Este proyecto corresponde al desarrollo de la Unidad 9 - PostContenido 2, donde se amplían las funcionalidades del PostContenido 1 mediante la integración de diferentes mecanismos de seguridad utilizando Spring Security.

El objetivo principal es garantizar la protección de la aplicación frente a vulnerabilidades comunes como accesos no autorizados, ataques XSS y CSRF, además de implementar buenas prácticas de seguridad en aplicaciones web modernas.

 Objetivos del proyecto
Implementar control de acceso basado en roles utilizando @PreAuthorize
Diseñar una página personalizada para errores de tipo 403 - Forbidden
Mitigar ataques de tipo Cross-Site Scripting (XSS)
Configurar cabeceras de seguridad (Content Security Policy - CSP)
Proteger las rutas críticas contra ataques CSRF
Validar el correcto funcionamiento de cada mecanismo de seguridad
 Tecnologías utilizadas
Java 17
Spring Boot
Spring Security
Thymeleaf
Maven
MySQL
HTML5 / CSS3
Git & GitHub
 Estructura del proyecto
 proyecto
 ┣  src
 ┃ ┣  main
 ┃ ┃ ┣  java
 ┃ ┃ ┣  resources
 ┃ ┃ ┃ ┣  templates
 ┃ ┃ ┃ ┣  static
 ┃ ┃ ┃ ┗  application.properties
 ┣  img
 ┃ ┣  403.png
 ┃ ┣  xss.png
 ┃ ┗  cspheader.png
 ┣  pom.xml
 ┗  README.md
 Configuración del entorno
1. Base de datos

Crear la base de datos en MySQL:

CREATE DATABASE estudiantes_db;
2. Configuración de credenciales

Editar el archivo:

src/main/resources/application.properties

Ejemplo:

spring.datasource.url=jdbc:mysql://localhost:3306/estudiantes_db
spring.datasource.username=root
spring.datasource.password=tu_password
spring.jpa.hibernate.ddl-auto=update
3. Ejecución del proyecto

Desde la terminal:

mvn spring-boot:run

Luego acceder desde el navegador:

http://localhost:8080
 Implementación de seguridad
 1. Control de acceso con @PreAuthorize

Se implementó control de acceso basado en roles para restringir ciertas funcionalidades únicamente a usuarios autorizados.

Ejemplo:

@PreAuthorize("hasRole('ADMIN')")
@GetMapping("/listar")
public String listarUsuarios() {
    return "lista";
}

 Resultado esperado:

Usuarios con rol USER no pueden acceder
Se redirige automáticamente a una página 403

![alt text](captures/xss.png)
![alt text](image.png)
![alt text](image-1.png)

 Autor

Mauricio Calderón
Estudiante de Ingeniería de Sistemas
Universidad de Santander (UDES) - Cúcuta