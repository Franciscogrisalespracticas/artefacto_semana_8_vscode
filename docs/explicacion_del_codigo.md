# Explicacion clara del codigo

Archivo principal:

```text
src/produccion_rural.py
```

## 1. Comentario inicial

El programa inicia con un texto entre triples comillas. Ese texto explica el proposito del archivo.

Sirve para que cualquier persona que abra el codigo entienda rapidamente de que se trata.

## 2. Funcion `pedir_numero_positivo`

Esta funcion pide un dato numerico al usuario.

Su tarea es validar que el dato:

- Sea un numero.
- No sea negativo.

Si el usuario escribe texto o un numero negativo, el programa muestra un mensaje de error y vuelve a pedir el dato.

Esto permite practicar validacion de entradas.

## 3. Funcion `registrar_produccion`

Esta funcion recibe la cantidad de dias que se van a registrar.

Luego usa un ciclo `for` para repetir el registro dia por dia.

En cada repeticion pide:

- Litros de leche producidos.
- Kilos de maiz cosechados.

Despues acumula los valores en dos variables:

- `total_leche`
- `total_maiz`

## 4. Funcion `mostrar_reporte`

Esta funcion recibe:

- Cantidad de dias.
- Total de leche.
- Total de maiz.

Luego calcula:

- Promedio diario de leche.
- Promedio diario de maiz.

Tambien usa condicionales `if` para generar alertas.

Ejemplo:

Si el promedio de leche es menor que 8, muestra una alerta de baja produccion.

## 5. Funcion `main`

Es la funcion principal.

Organiza el orden general del programa:

1. Muestra el titulo.
2. Pide la cantidad de dias.
3. Verifica que no sean cero dias.
4. Registra la produccion.
5. Muestra el reporte final.

## 6. Linea final del programa

```python
if __name__ == "__main__":
    main()
```

Esta linea indica que el programa debe iniciar ejecutando la funcion `main` cuando se corre desde la terminal.

## 7. Conceptos que practica el programa

- Variables.
- Entrada de datos.
- Salida de datos.
- Ciclos.
- Condicionales.
- Funciones.
- Validacion de datos.
- Ejecucion desde terminal.
- Verificacion de resultados.
