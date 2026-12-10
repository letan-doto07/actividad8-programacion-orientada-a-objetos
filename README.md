 ACTIVIDAD 8: PROGRAMACIÓN ORIENTADA A OBJETOS (POO) EN C++ — JUEGO DE NAVES EN CONSOLA (class Nave) - LPR 5° 3° A-B (Presencial/Virtual Asincrónico - Actividades de Contingencia y Continuidad Pedagógica) 2026

Autor: León Melgarejo
Docente: York Elías Mansilla Muñoz
Versión: 1.0.0
Descripción
El usuario juega con una nave moviendose de izquierda a derecha destruyendo metioritos

struct Partida agrupa los datos de una partida.
cin.ignore() limpia el búfer antes de getline(cin, ...).
Menú
Opción	Acción
1	Jugar una partida 
2 agregar nombre
3	Salir
Compilar y ejecutar (PowerShell, desde la raíz del repo)
g++ -std=c++11 src/main.cpp -o src/.exe
.\src\juegodenaves.exe
En Linux/macOS: g++ -std=c++11 src/main.cpp -o juegodenaves && ./piedrapapelotijera. Es importante ejecutar desde la raíz porque el archivo se guarda en data/. Si el equipo no permite compilar se puede usar OnlineGDB.

Estructura del repositorio

```
/juegodenaves/
├── .gitattributes                  <-- Normalización de finales de línea
├── .gitignore                      <-- Exclusiones (.exe, *.out, .vscode/)
├── LICENSE                         <-- Licencia MIT escolar
├── README.md                       <-- Portada del proyecto
├── docs/                           <-- Carpeta de Documentación Formal
│   ├── InformeEEST1_LPR2026_ACT08_G03_v1.0.0.pdf <-- Informe en formato APA v7
│   └── manuales/
│       ├── manual_programador_v1.0.0.pdf <-- Manual Técnico (Ver plantilla)
│       └── manual_usuario_v1.0.0.pdf     <-- Guía de uso (Ver plantilla)
├── CHANGELOG.md                <-- Historial de versiones del software
├── src/                            <-- Código fuente C++
│   └── main.cpp                    
└── capturas/                       <-- Evidencias de ejecución (.png)
    └── combate_consola.png         <-- Captura de tu consola con tu nombre y apellido
```
Repositorios remotos (Dual-Push)
GitHub: https://github.com/letan-doto07/actividad8-programacion-orientada-a-objetos
GitLab: https://gitlab.com/algo-group6041647/actividad8-programacion-orientada-a-objetos
