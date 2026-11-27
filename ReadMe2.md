# Lab_OpenSSL
SEGURIDAD EN PHP CON OPENSSL 


# 👤 Datos Personales

```
Nombres: Victor Flavio 8-1043-1371
         Joshua Reyes 8-1041-2107

Universidad: Universidad Tecnológica de Panamá (UTP)

Entorno de Trabajo: Windows 11, WampServer64, PHP 8.5.0, Visual Studio Code, OpenSSL

```


# Parte 1: Tabla de Funciones Criptográficas Utilizadas


|Componente / Función | Propósito Principal | Parámetros Principales | Valor Devuelto | Explicación Técnica y de Seguridad|
|-----------|---------------------|------------------------|----------------|---------------------------|
|`Database::getConnection()`|Establece la conexión PDO hacia la base de datos usando un usuario con privilegios mínimos.|`$host, $dbName, $username (app_2fa_user), $password.`|Evita el uso de root o superusuarios en la aplicación, reduciendo el impacto ante una eventual vulneración de la capa web.
|`Csrf::generarToken()` / `Csrf::validarToken()`|Genera y verifica tokens aleatorios en sesión para mitigar ataques Cross-Site Request Forgery (CSRF).|`$_SESSION['_csrf_token_2fa'], $tokenRecibido.`|string (token hex de 32 bytes) o bool (true si coincide con hash_equals).|Impide que sitios externos forjen peticiones POST válidas sin conocer el token de sesión del usuario autenticado.
|`Sanitizador`|Limpia y normaliza entradas de usuario antes de validarlas o persistirlas.|`limpiarTexto(), limpiarUsuario(), limpiarCorreo(), limpiarCodigoOtp().`|string saneado y acotado según el tipo de dato.|Reduce riesgos de inyección, formato corrupto o caracteres no esperados mediante métodos estáticos reutilizables.
|`RegistroFormulario`|Encapsula la lógica POO de registro, validación frontend/backend, detección de duplicados y generación de secreto 2FA.|`validarDatos(), existeDuplicado(), generarSecreto2FA(), construirOtpAuthUri(), registrarUsuario().`|Arreglo de errores, bool, secreto Base32, URI otpauth:// o int (ID insertado).|Aplica separación de responsabilidades (POO) y usa transacciones SQL (beginTransaction / commit / rollBack) para mantener consistencia.
|`Auth2FA`|Gestiona autenticación de credenciales, cálculo/verificación TOTP (2FA/QR) y registro de auditoría.|`autenticarCredenciales(), calcularTotp(), verificarCodigo2FA(), registrarBitacora().`|`?array` (datos de usuario), código OTP de 6 dígitos, `bool` o registro en `bitacora_2fa.`|Exige dos factores antes de habilitar el acceso completo y deja trazabilidad de intentos exitosos y fallidos.
|`HashManager`|Genera y valida hashes criptográficos de contraseñas o textos desde una interfaz POO.|`generarHash($textoPlano), validarHash($textoPlano, $hashGuardado).`|string (hash Argon2id / PASSWORD_DEFAULT) o bool.|Utiliza funciones nativas seguras de PHP (password_hash y password_verify) con sal aleatoria por cada hash.


# Parte 2: Cuadro Comparativo (OpenSSL vs. Libsodium)

|OpenSSL | |
|---|---
|Enfoque| Restringir la cuenta usada por la aplicación únicamente a las operaciones estrictamente necesarias (SELECT, INSERT, UPDATE) sobre la base de datos del proyecto.
|Ventajas| Limita el alcance de un compromiso de aplicación: no puede borrar tablas (DROP), alterar estructura (ALTER) ni actuar como root.
|Consideraciones| Requiere auditar y mostrar explícitamente los permisos otorgados en pantalla mediante SHOW GRANTS y mantener credenciales separadas de administración.|

|Autenticación 2FA + Sesión de Confirmación QR| |
|---|---
|Enfoque| Combinar validación de credenciales con verificación de código 2FA/QR y una variable de sesión dedicada ($_SESSION['qr_solicitud_confirmada']).
|Ventajas| Añade un segundo factor basado en secreto/TOTP antes de otorgar acceso y separa claramente la fase de confirmación QR del ingreso final.
|Consideraciones| Depende de la sincronización de hora y del correcto manejo del ciclo de vida de las variables de sesión al redirigir.|

|Protección Anti-CSRF + Sanitización POO| |
|---|---
|Enfoque| Validar tokens aleatorios en cada formulario POST junto con sanitización y validación en cliente y servidor.
|Ventajas| Bloquea solicitudes falsificadas entre sitios y normaliza datos de usuario, correo y códigos OTP antes de consultar o guardar.
|Consideraciones| Exige incluir el campo oculto csrf_token en cada formulario y regenerar/validar el token en cada envío.|


# Parte 3: Descripción del Proyecto
Este proyecto implementa un sistema web en PHP (POO) sobre WampServer64 que cumple con los criterios del Parcial Práctico 2FA:

    Base de Datos y Privilegios Mínimos: Creación de la base parcial_2fa, tablas usuarios y bitacora_2fa, y usuario limitado app_2fa_user@localhost auditado con SHOW GRANTS.

    Registro, Validaciones y Código QR: Formulario con validaciones frontend/backend, verificación de usuario/correo duplicados, protección Anti-CSRF y generación de secreto/URI/QR 2FA.

    Flujo Login + QR + Interfaz Hash POO: Inicio de sesión, verificación de código QR/2FA, sesión de confirmación de solicitud QR exitosa y herramienta POO para generar y validar hashes, todo con diseño CSS personalizado.

## 📁 Estructura de Archivos
sql/setup_db.sql -> Script de creación de base de datos, tablas, usuario con privilegios mínimos y SHOW GRANTS.

config/Database.php -> Clase de conexión PDO utilizando app_2fa_user@localhost.

classes/Csrf.php -> Generación, validación y regeneración de tokens Anti-CSRF.

classes/Sanitizador.php -> Clase con métodos estáticos para sanitizar textos, usuarios, correos y códigos OTP.

classes/RegistroFormulario.php -> Clase POO para validar registro, evitar duplicados, generar secreto 2FA y guardar usuarios.

classes/Auth2FA.php -> Clase POO para autenticar credenciales, validar códigos 2FA/TOTP y registrar bitácora.

classes/HashManager.php -> Clase POO para generar y validar hashes.

assets/styles.css -> Hoja de estilos CSS para formularios, tarjetas, alertas y vistas.

privilegios_db.php -> Vista que muestra el comando SHOW GRANTS y los privilegios concedidos en pantalla.

registro.php -> Formulario de registro con validaciones, Anti-CSRF y generación de Código QR.

login_2fa.php -> Inicio de sesión previo a la solicitud de verificación de Código QR.

confirmar_qr.php -> Verificación de código QR y confirmación en sesión de que la fase fue exitosa.

dashboard.php -> Vista protegida tras confirmar el código QR con aviso de éxito y cierre de sesión.

hash_tool.php -> Interfaz web POO para generar y validar hashes.

logout.php -> Cierre limpio de sesión.


## 📸 Evidencias de Ejecución (Capturas de Pantalla)

### 1. Cifrado Asimétrico RSA
> ![Cifrado RSA](<img width="1315" height="690" alt="Screenshot 2026-11-15 222851" src="https://github.com/user-attachments/assets/b2ff2d27-9102-4a3c-9a5c-d0f998b8733a" />
img/cifrado_rsa.png) 

### 2. Firma Digital Válida
> ![Firma Digital](<img width="1432" height="627" alt="Screenshot 2026-11-15 223439" src="https://github.com/user-attachments/assets/a101dda5-53b0-43a1-8fdd-8fbe4dc2821b" />
img/firma_digital.png)

### 3. Cifrado con Libsodium
> ![Libsodium](<img width="1167" height="717" alt="Screenshot 2026-11-16 222138" src="https://github.com/user-attachments/assets/af3a9460-7334-4e21-aa9c-3eec5db9b47a" />
img/sodium_preview.png)

### 4. Agregado: Formulario Dinámico
> ![Formulario Dinamico] <img width="1502" height="677" alt="Screenshot 2026-11-16 221747" src="https://github.com/user-attachments/assets/8133d179-625d-4847-9448-2765b68e3a67" />


# Conclusiones
La implementación conjunta de usuarios de base de datos con privilegios mínimos, clases orientadas a objetos con responsabilidades claras, sanitización estática, tokens Anti-CSRF y verificación en dos pasos (2FA) mediante código QR permite construir aplicaciones web más sólidas frente a accesos no autorizados, manipulación de datos y falsificación de solicitudes. Asimismo, contar con una base de datos ordenada y una interfaz cuidada facilita tanto la auditoría del sistema como su mantenimiento.

