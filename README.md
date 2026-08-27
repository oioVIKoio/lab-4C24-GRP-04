201~200~# Proyecto Grupal - Laboratorio de Software

Este repositorio ha sido creado para el desarrollo colaborativo de las actividades de laboratorio. Aquí centralizaremos nuestro código, documentación y control de versiones del equipo.

---

## Integrantes del Equipo
* **[Tu Nombre y Apellido]** - *Líder del Repositorio*
* **[Nombre de Compañero 1]** - *Desarrollador*
* **[Nombre de Compañero 2]** - *Desarrollador*
* **[Nombre de Compañero 3]** - *Desarrollador*

---

## Guía de Inicio Rápido (Para el Equipo)

Si eres miembro del equipo, sigue estos pasos para configurar tu entorno local y empezar a colaborar correctamente.

### 1. Clonar el Proyecto
Abre tu terminal en una carpeta limpia y ejecuta:
```bash
git clone https://github.com[REEMPLAZA_CON_EL_NOMBRE_DE_TU_REPO].git
cd [REEMPLAZA_CON_EL_NOMBRE_DE_TU_REPO]
```

### 2. Flujo de Trabajo Diario (Evitar Conflictos)
Para trabajar en orden y no romper el código de los demás, sigamos siempre estos pasos:

* **Antes de empezar a programar**, actualiza tu carpeta local con lo último que subieron tus compañeros:
  ```bash
    git pull origin main
      ```
      * **Después de hacer tus cambios**, agrégalos al stage y haz tu commit explicativo:
        ```bash
          git add .
            git commit -m "Explicación corta de lo que agregaste o arreglaste"
              ```
              * **Sube tus cambios** al repositorio remoto en GitHub:
                ```bash
                  git push origin main
                    ```

                    ---

                    ## Reglas del Repositorio
                    1. **Mensajes de Commit Claros:** Evitar poner cosas como "cambios" o "fix". Es mejor usar descripciones como `"Agregado archivo de configuración"` o `"Corregido error en la función principal"`.
                    2. **Hacer Pull Siempre:** Recuerda tirar un `git pull` antes de empezar cualquier sesión de trabajo para evitar conflictos de código pesados.
                    3. **No subir archivos basura:** No olvides configurar tu `.gitignore` para no subir archivos temporales (`.tmp`, `.log`, etc.).
                    
