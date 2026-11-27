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


|Función PHP | Propósito Principal | Parámetros Principales | Valor Devuelto | Explicación Criptográfica|
|-----------|---------------------|------------------------|----------------|---------------------------|
|`openssl_pkey_new()`|Genera un nuevo par de claves criptográficas asimétricas (pública y privada).|Array de configuración `(private_key_bits, private_key_type, etc.).`|"Un recurso (resource) con la clave en caso de éxito, o false en caso de fallo."|Utiliza algoritmos como RSA para establecer una base asimétrica donde lo que cifra la clave pública solo puede ser descifrado por la clave privada.
|`openssl_public_encrypt()`|Cifra un texto plano utilizando exclusivamente la Clave Pública.|`$data, &$encrypted, $public_key.`|Retorna true en éxito o false en error.|Garantiza confidencialidad: solo el poseedor de la clave privada correspondiente podrá revertir el proceso y leer el mensaje.
|`openssl_private_decrypt()`|,Revierte el cifrado asimétrico utilizando la Clave Privada.|`$data, &$decrypted, $private_key.`|Retorna true en éxito o false en error.|Permite recuperar el texto original asegurando que el mensaje fue cifrado para este par de llaves específico.
|`openssl_sign()`|,Genera una firma criptográfica digital para un bloque de datos.|`$data, &$signature, $private_key, $algo` (ej. SHA256).|Retorna true en éxito o false en error.|Garantiza autenticidad e integridad: demuestra que el mensaje fue creado por el tenedor de la clave privada y que no ha sufrido alteraciones.
|`openssl_verify()`|,Valida la autenticidad de una firma digital usando la Clave Pública.|`$data, $signature, $public_key, $algo.`|"Devuelve 1 si es válida, 0 si es inválida, -1 si hay error."|Permite al receptor comprobar fehacientemente que el mensaje no fue alterado en tránsito y que proviene del emisor legítimo.
|`sodium_crypto_secretbox()`|,Realiza cifrado autenticado simétrico de alto rendimiento.|`$plain_text, $nonce, $key.`|Devuelve el texto cifrado binario.|Pertenece a Libsodium; utiliza un esquema AEAD (Authenticated Encryption with Associated Data) que previene ataques de manipulación de texto cifrado.


# Parte 2: Cuadro Comparativo (OpenSSL vs. Libsodium)

|OpenSSL | |
|---|---
|Enfoque| Diseñado originalmente para manejar una gran variedad de protocolos complejos (como SSL/TLS, certificados X.509 y operaciones generales de infraestructura de clave pública - PKI).
|Ventajas| Es extremadamente versátil y estándar en la industria para certificados y criptografía asimétrica (RSA/ECC).
|Desventajas en código| Es fácil cometer errores de implementación (mal uso de vectores de inicialización o modos de operación) si no se configuran correctamente las funciones nativas.|

|Libsodium | |
|---|---
|Enfoque| Diseñado específicamente para ser seguro por defecto y fácil de usar por desarrolladores, minimizando los errores humanos de configuración.
|Ventajas| Utiliza algoritmos modernos y veloces (como XSalsa20 y Poly1305). Combina el cifrado y la autenticación automáticamente en una sola función (AEAD), lo que elimina vulnerabilidades comunes de manipulación.
|Desventajas| Menos enfocado en la gestión compleja de certificados X.509 en comparación con OpenSSL.|


# Parte 3: Descripción del Proyecto
Este proyecto implementa y demuestra el uso práctico de funciones criptográficas en PHP utilizando dos enfoques:
1. **OpenSSL:** Implementación de cifrado asimétrico (RSA) y firmas digitales para garantizar confidencialidad, autenticidad e integridad.
2. **Libsodium:** Demostración de cifrado autenticado moderno de alto rendimiento para entornos web seguros.


## 📁 Estructura de Archivos
* `index.php` -> Script de cifrado y descifrado asimétrico básico (RSA).
* `firma.php` -> Script de generación y verificación de firmas digitales (SHA256).
* `cifrado_form.php` -> Formulario web interactivo para cifrado dinámico de mensajes.
* `sodium.php` -> Implementación de cifrado autenticado simétrico con Libsodium.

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

