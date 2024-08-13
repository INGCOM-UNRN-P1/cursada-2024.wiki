# ¿Qué es git?
Git es una herramienta que nos ayudará a manejar nuestros archivos en la materia al almacenarlos en la nube (en repositorios).

# Configuración de la herramienta
Debemos crear nuestra cuenta en github.com y luego iniciar sesión en git a través de nuestra terminal con [`gh auth login`](https://cli.github.com/manual/gh_auth_login)

# Clonando el repositorio
Una vez ya iniciada sesión debemos clonar el repositorio creado para nosotros con el link que se envía por email.

Para clonarlo, debemos copiar el link de nuestro repositorio, para eso clickeamos el botón verde que dice "Code", elegimos la opción de `https` y copiamos esa URL.

![image](https://github.com/user-attachments/assets/507b3976-2111-4e4b-87cc-35631e5e90c4)

Con esa dirección copiada, corremos `git clone <link en el portapapeles>` en la carpeta donde queremos guardar el repositorio.

# Guardar cambios
Para subir nuestros ejercicios debemos correr:
1. `git add <nombre del archivo>` para agregar los archivos.
2. `git commit -m "MENSAJE"` para crear un commit (Un cambio).
3. `git push` para subir los cambios.


***
~ Con aportes de [loloide ＊](https://github.com/loloide) 