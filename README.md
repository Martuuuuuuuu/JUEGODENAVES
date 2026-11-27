# JUEGO DE NAVES

Trabajo práctico de Laboratorio de Programación, Actividad 8.

**Alumna:** Martina Araujo
**Curso:** 5° 3°
**Escuela:** E.E.S.T. N° 1 "Eduardo Ader", Vicente López
**Docente:** Mansilla Muñoz York
**Año:** 2026


## Descripción del proyecto
Este repositorio contiene el desarrollo de la Actividad 8 de Laboratorio de Programación, un simulador de
combate espacial en consola escrito en C++. El jugador controla una nave con las teclas W, A, S y D,
dispara con la barra espaciadora y debe evitar los asteroides que descienden desde la parte superior de la
pantalla. La nave dispone de tres vidas y cada impacto de un asteroide descuenta una. Al llegar a cero se
muestra el mensaje de fin de partida.

La propuesta de la actividad es introducir la programación orientada a objetos a partir de lo trabajado con
estructuras en la Actividad 7. Una clase reúne los datos y las funciones que operan sobre ellos dentro de
una misma entidad, y permite restringir el acceso a los atributos para que no se modifiquen de forma
accidental desde el programa principal. El código base se entrega resuelto para concentrar el trabajo en
la lectura y la interpretación, y sobre esa base se incorpora una funcionalidad adicional elegida por la
alumna.

El trabajo se completa con la documentación formal en formato APA v7, el manual del programador, el manual
del usuario y el versionado del proyecto en dos repositorios remotos.


## Controles
| Tecla | Acción |
|-------|--------|
| W | Desplazar la nave hacia arriba |
| A | Desplazar la nave hacia la izquierda |
| S | Desplazar la nave hacia abajo |
| D | Desplazar la nave hacia la derecha |
| Espacio | Disparar |

Al iniciar, el programa solicita el nombre y apellido del piloto, que se muestra en el HUD junto con las
vidas y el puntaje. Este dato permite identificar al autor del trabajo en la captura de pantalla.


## Funcionalidad agregada
La funcionalidad elegida fue el sistema de puntaje. Consiste en un contador que comienza en cero y suma
diez puntos por cada asteroide destruido con una bala, y se muestra en el HUD actualizado en tiempo real.

La integración requirió tres modificaciones. En primer lugar se declaró la variable `int score = 0;` al
comienzo de `main()`. En segundo lugar se agregó la impresión del puntaje en el HUD, dentro del bucle
principal. Por último se incorporó la instrucción `score += 10;` en el bloque de colisión entre bala y
asteroide, antes de liberar la bala y regenerar el asteroide. La ubicación de esta última línea es
deliberada, ya que colocarla en el momento en que la bala sale de pantalla sumaría puntos sin que exista
un impacto real.


## Diseño de las clases
El programa define tres clases. `Nave` almacena la posición y la cantidad de vidas, y resuelve su propio
dibujo, borrado y desplazamiento. `Asteroide` almacena su posición, desciende una fila por ciclo y, al
llegar al borde inferior, reaparece en la parte superior en una columna aleatoria. `Bala` almacena su
posición, asciende y notifica cuando abandona el área de juego para que el programa la elimine.

En las tres clases los atributos se declaran en la sección `private` y los métodos en `public`, lo que
constituye la aplicación del encapsulamiento. Si el atributo de vidas fuera público, cualquier instrucción
del programa principal podría asignarle un valor arbitrario y alterar el funcionamiento del juego. Al
mantenerlo privado, la única vía de modificación es el método `reducirVida()`, que descuenta exactamente
una unidad.

El constructor se ejecuta en el momento de creación del objeto. En el caso de `Nave(int _x, int _y, int
_vidas)` recibe la posición inicial y la cantidad de vidas y las asigna de forma conjunta, lo que evita
que el objeto quede parcialmente inicializado.

Los asteroides y las balas se almacenan en vectores de punteros. Cada elemento se crea con `new`, se
libera con `delete` cuando deja de ser necesario y se retira del vector mediante `erase`, de modo que la
cantidad de objetos activos varía durante la partida sin reservar memoria innecesaria.


## Estructura del repositorio
juegodenaves/
├── .gitattributes
├── .gitignore
├── LICENSE
├── README.md
├── CHANGELOG.md
├── docs/
│   ├── InformeEEST1_LPR2026_ACT08_AraujoMartina_v1.0.0.pdf
│   └── manuales/
│       ├── manual_programador_v1.0.0.pdf
│       └── manual_usuario_v1.0.0.pdf
├── src/
│   └── main.cpp
│       └── juegodenaves.exe
└── capturas/
    ├── combate_consola.png
    └── game_over_consola.png

El archivo `.gitignore` excluye los ejecutables `.exe`, los archivos `.out` y la carpeta `.vscode/`. La
licencia utilizada es MIT, la misma adoptada en los proyectos anteriores de la materia.


## Compilación y ejecución
El programa utiliza las bibliotecas `windows.h` y `conio.h`, por lo que su compilación y ejecución se realizan en Windows.

También puede compilarse desde Visual Studio Code con la extensión de C/C++, teniendo en cuenta que el
ejecutable debe generarse dentro de la carpeta `src/`.
Usando los siguientes comandos en la Terminal:
```
1- g++ src/main.cpp -o src/repasogeneral.exe
2- .\src\repasogeneral.exe
```


## Control de versiones
El proyecto se versiona con Git y se publica de forma simultánea en GitHub y GitLab. Para subir los
cambios a ambos remotos:
```
- GitHub: https://github.com/Martuuuuuuuu/JUEGODENAVES
- GitLab: https://gitlab.com/Martuuuuuuuu/JUEGODENAVES
```