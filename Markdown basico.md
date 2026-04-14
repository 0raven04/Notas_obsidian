```insta-toc
---
title:
  name: Table of Contents
  level: 1
  center: false
exclude: ""
style:
  listType: dash
omit: []
levels:
  min: 1
  max: 6
---

# Table of Contents

- Encabezados
- Estilo de letra
    - Negrita
    - Cursiva
    - Resaltar
    - Tachar
    - Combinaciones
- Listas
    - Sin orden
    - Con orden
- Tareas
- Links
- Imagenes
- Citas
- Divisiones horizontales
- Codigo
    - Porcion
    - Inline
- Tablas
- Pies de pagina
- Callouts
    - Tipos de callouts
        - Note
        - Abstract
            - Aliases
        - Info
        - Todo
        - Tip
            - Aliases
        - Sucess
            - Aliases
        - Question
            - Aliases
        - Warning
            - Aliases
        - Failure
            - Aliases
        - Danger
            - Aliases
        - Bug
        - Example
        - Quote
            - Aliases
- Transclusiones
    - Transclusiones de titulos
    - Transclusiones de otros contenidos
- Contenido externo
    - Pdfs
        - Referenciar pagina
        - Referenciar contenido
        - Redimensionar
    - Imagenes
        - Redimensionar
            - Absoluto
            - Relativo
    - Videos
```
# Encabezados

![[Pasted image 20251115211103.png]]

# Estilo de letra

## Negrita

- Texto en **negrita** con 2 asteriscos.
- Otro texto en __negrita__ con 2 guiones bajos.

![[Pasted image 20251115211439.png]]
## Cursiva

- Texto en *cursiva* con 1 asterisco.
- Otro texto en _cursiva_ con 1 guion bajo.

![[Pasted image 20251115211657.png]]
## Resaltar

- Texto ==resaltado== con doble guion.
![[Pasted image 20251115212243.png]]
## Tachar

- Texto ~~tachado~~ con doble pestana.
![[Pasted image 20251115212310.png]]
## Combinaciones

- ***Negrita y cursiva***
- ==**Negrita resaltada**==
- ~~**Negrita tachada**~~
- *==Cursiva resaltada==*
- *~~Cursiva tachada~~*
- ==~~Resaltada tachada~~==.


# Listas

## Sin orden

+ Item con simbolo +
- Item con simbolo -
* Item con simbolo *

## Con orden

1. Item con 1.
2. Item con tab
3. Item con tab
4. Item con tab

# Tareas

- [ ] Tarea 1 sin realizar  - [ ]
- [x] Tarea 2 realizada - [x]

# Links

[texto de enlace](https://www.youtube.com/watch?v=pxpJnqbRRAU&list=PL4TbrTdoQBY8dPQYlTPg3mjQzse5jgiWF&index=6) (texto de enlace) [enlace]

# Imagenes

![[ruta de la imagen]]  
![[Pasted image 20251115214352.png]]
# Citas

> Cita creada mediante >


# Divisiones horizontales

--- 
Se crean con --- y ***
***

# Codigo

## Porcion

Comillas triples
![[Pasted image 20251115220823.png]]

``` C++
#include <iostream>

int main() {
    std::cout << "¡Hola Mundo!";
    return 0;
}

```

## Inline

Comillas simples
![[Pasted image 20251115221256.png]]
`int main() { std::cout << "¡Hola Mundo!";return 0;}`

# Tablas

**ctrl + p**  _Insertar tabla_

| Encabezado 1 | Encabezado 2 |     |
| ------------ | ------------ | --- |
| asas         |              |     |
| Contenido 1  | Contenido 2  |     |
| asas         | dsds         |     |
# Pies de pagina

![[Pasted image 20251115222317.png]]

Nos referimos a esta fuente. [^1] . Otra fuente [^2]

[^1]: Fuente 1.
[^2]: Otra fuente 2

# Callouts

Sirven como mensajes con cierto tipo de contenido; advertencia, sugerencia, buena practica, etc.

![[Pasted image 20251116152705.png]]
**ctrl + p** _insertar destacado_ 

 [!note]- para colapsar

>[!note]- Titulo
>Contenido ==hola== 
>![[Pasted image 20251116152757.png]]

## Tipos de callouts

### Note

> [!Note] Nota
> Contenido de nota

### Abstract 

> [!Abstract] Abstracto
> Contentido abstracto

#### Aliases 
- summary
- tldr

### Info


> [!Info] Informacion
> Contenido informativo

### Todo

> [!todo] To-do
> Por hacer

### Tip

> [!tip] Tip
> Tip 

#### Aliases
- hint
- important

### Sucess

> [!Sucess] Exito
> Mensaje de succes

#### Aliases
- check
- done

### Question


> [!question] Pregunta
> Quieen fue?

#### Aliases
- Help
- FAQ
### Warning


> [!warning] Advertencia
> Han sido advertidos

#### Aliases
- caution
- attention

### Failure

> [!failure] Falla
> Ha ocurrido una falla

#### Aliases
- fail
- missing

### Danger

> [!danger] Peligro
> puede suceder esto

#### Aliases
- Error

### Bug


> [!bug] Bug
> Se bugea

### Example


> [!example] Ejemplo
> Asi mira

### Quote 

> [!quote] Cita
> "hasasas seffas ersdsd."

#### Aliases
- cite

# Transclusiones

Para incluir una referencia de una nota, previsualizarla y editarla [[]]
[[prueba]]

Si se quiere visualizarla completamente incluye un signo de admiracion ![[]]
![[Bienvenido]]

## Transclusiones de titulos

Despues del titulo de la nota se inserta # y se anade el titulo

[[Plan DevOps#Go]]

Si se busca otro nombre para el link se anade | y el texto deseado

[[Plan DevOps#Go| Go del plan DevOps]]

## Transclusiones de otros contenidos

Despues del titulo de la nota se inserta ^ y se anade el contenido

[[Conducta#^59d7a1]]

Si se busca otro nombre para el link se anade | y el texto deseado

[[Conducta#^59d7a1|pantallas]]


# Contenido externo

## Pdfs

con [[]] para insertar la fuente y ![[]] para visualizarla

[[Number_Theory_with_Computations_Springer_Undergraduate_Mathematics.pdf]]

![[Number_Theory_with_Computations_Springer_Undergraduate_Mathematics.pdf#height=300]]


### Referenciar pagina

Inserta la referencia y anade al final del nombre del archivo # page=78

[[Number_Theory_with_Computations_Springer_Undergraduate_Mathematics.pdf#page=50]]

### Referenciar contenido

Seleccionar contenido, **click derecho** y **copiar enlace a esta seleccion**

[[Number_Theory_with_Computations_Springer_Undergraduate_Mathematics.pdf#page=24&selection=237,0,269,6|Number_Theory_with_Computations_Springer_Undergraduate_Mathematics, página 24]]

### Redimensionar

Al final del nombre anade # height= 300

## Imagenes

Se inserta con [[]] o copiando y pegando.

![[485717853_18036353171563010_1813216665268196506_n.jpg]]

### Redimensionar

#### Absoluto

Inserta despues del link:    _| ancho x alto_

![[485717853_18036353171563010_1813216665268196506_n 1.jpg|200x150]]
#### Relativo

Inserta despues del link:  _| relacion de tamano_
![[485717853_18036353171563010_1813216665268196506_n 1.jpg|300]]


## Videos

![[COMO HACER MANTENIMIENTO PREVENTIVO DE SOFTWARE A MI ORDENADOR.mp4]]