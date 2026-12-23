# Modulo imperativo
Se trabajara con uno de los **paradigmas de programación** más común, el paradigma **imperativo**.

## Destacados

Métodos de ordenación.

- Ordenación por inserción.
- Ordenación por selección.

**Método de inserción:**

```Pascal
    // Metodo de insercion
  for i := 2 to dimL do // recorro el vector desde la segunda posicion
  begin
    actual := v[i]; // guardamos el valor a ordenar
    j := i - 1; // este es el "verdadero" indice del vector, ya que el vector comienza en 1.

    {
      Aclaracion: "j" y "i" van a ir avanzando juntos, como una pareja de [..j, i]. Evaluamos de "i" hacia atras.

      Logica:
      Dado un vector de n elementos, para ordenar el elemento i, debemos compararlo con los elementos anteriores a el, es decir, desde i-1 hasta 1.
    }

    while (j > 0) and (v[j] > actual) do // (J es mayor a 0) y (anterior es mayor al actual)
    begin
      v[j + 1] := v[j]; // el siguiente a anterior toma el valor del anterior, es decir, lo corremos una posicion a la derecha.
      j := j - 1; // disminuimos la posicion "j".
    end;
    v[j + 1] := actual; // ubicamos actual en la posicion calculada.
    {Nota: si j es 0, actual va enla posicion 1, si j es 1, actual va en la posicion 2, etc.}
  end;
```

**Método de selección:**

``` Pascal
    {
    Variables
 - masChico (item): el valor mas chico encontrado hasta el momento.
 - j: se usa, como indice, para recorrer desde "i" en adelante.
 - pos: se usa para comparar "j" (valor actual) con su valor anterior. "pos" va a ser siempre el anterior a "j".
    }

for i:=1 to dimL-1 do
 begin
    pos := 1;
    for j := i+1 to dimL do
     begin
        if(v[j] < v[pos]) then pos := j;

        masChico := v[pos]; // guardamos el valor más chico para que no se pierda. esta en la posicion "pos", siempre.
        v[pos] := v[i]; // si queremos poner el valor más chico en la posicion "i", tenemos que liberar esa posición.
        v[i] := masChico; // finalmente, colocamos el valor mas chico encontrado hasta el momento en la posicion "i".
     end;
 end;
```
