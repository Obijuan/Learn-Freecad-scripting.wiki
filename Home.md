# LOG

Pruebas y experimentos para prender Scripting en Freecad...

# Jueves, 3-Sep-2026

Empezamos con el "hola mundo". Arrancamos FreeCAD

![](https://github.com/Obijuan/Learn-Freecad-scripting/blob/main/wiki/Log/images/2026-09-03-img-01-start.png)  

Pinchamos en **Macro/Macros**

![](https://github.com/Obijuan/Learn-Freecad-scripting/blob/main/wiki/Log/images/2026-09-03-img-02-macro.png)  

Y luego en **Create**

![](https://github.com/Obijuan/Learn-Freecad-scripting/blob/main/wiki/Log/images/2026-09-03-img-03-macro.png)  

Escribimos el **nombre del scrip**t y pinchamos en **OK**

![](https://github.com/Obijuan/Learn-Freecad-scripting/blob/main/wiki/Log/images/2026-09-03-img-04-macro.png)  

Se abre **el editor de python**. Ahí es donde vamos a escribir nuestros scripts de python, y a ejecutarlo. Por defecto se asigna la extensión **FCMacro**

![](https://github.com/Obijuan/Learn-Freecad-scripting/blob/main/wiki/Log/images/2026-09-03-img-05-editor.png)  

Vamos a activar también la **ventana de informes** (Report). Pinchamos en **View/Panels/Report View**

![](https://github.com/Obijuan/Learn-Freecad-scripting/blob/main/wiki/Log/images/2026-09-03-img-06-report.png)  

En el lateral aparece la pestaña de los informes (report)

![](https://github.com/Obijuan/Learn-Freecad-scripting/blob/main/wiki/Log/images/2026-09-03-img-07-report.png)  

En el editor escribimos el código del programa:

* **01-print.FCMacro**

```python
import FreeCAD

# -- Imprimir mensaje en la consola
FreeCAD.Console.PrintMessage("Holiiii\n")
```

![](https://github.com/Obijuan/Learn-Freecad-scripting/blob/main/wiki/Log/images/2026-09-03-img-08-prog-1.png)  

Para ejecutarlo pinchamos en **Macro/Execute macro** o pulsamos **Ctrl-F6** directamente

![](https://github.com/Obijuan/Learn-Freecad-scripting/blob/main/wiki/Log/images/2026-09-03-img-09-prog-2.png)  

En el panel **report** vemos el mensaje `Holiiii\n`

![](https://github.com/Obijuan/Learn-Freecad-scripting/blob/main/wiki/Log/images/2026-09-03-img-10-prog-3.png)  

La ventana de report se borra pinchando con el botón derecho y seleccionando la opción **Clear**

![](https://github.com/Obijuan/Learn-Freecad-scripting/blob/main/wiki/Log/images/2026-09-03-img-11-clear.png)  

## Ejemplo 2: Más impresiones en la consola

Para acceder con más facilidad al módulo FreeCAD usamos el alias `fc`. Para acceder a la función `FreeCAD.Console.PrintMessage` utilizamos `message`

```python
import FreeCAD as fc

# -- Alias para imprimir mensajes en la consola
message = fc.Console.PrintMessage

# -- Impresion de mensajes en la consola
message("Mensaje 1\n")
message("Mensaje 2\n")
message("Fin...\n")
```
Este es el resultado al ejecutarlo:

![](https://github.com/Obijuan/Learn-Freecad-scripting/blob/main/wiki/Log/images/2026-09-03-img-12-print-msg.png)  

## Ejemplo 3: Creando un cilindro

 🚧 TODO 🚧

```python
import Part

print("cylinder-1-example!!!!")

# -- Crear un cilindro: Radio de 20 mm, altura de 3 mm
cyl = Part.makeCylinder(20, 3)

# Mostrarlo en la interfaz gráfica 3D
# Si no hay un documento activo, lo crea
Part.show(cyl)
```

* https://wiki.freecad.org/FreeCAD_Scripting_Basics
* https://github.com/Obijuan/Freecad-utils



