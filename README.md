# Proyecto de Manejo de Estados - Módulo 6: Introducción a React

> Los Hooks en React revolucionaron la forma en que los desarrolladores manejan el estado y el ciclo de vida en los componentes. En particular, `useState` es un Hook fundamental que permite a los componentes funcionales gestionar su propio estado de manera sencilla y eficiente. Su uso es esencial para cualquier aplicación React, desde proyectos pequeños hasta aplicaciones web complejas.
---

## 🔴 Objetivo del proyecto

El objetivo de este proyecto es crear una lista de compras interactiva usando `useState`. El usuario podrá agregar productos a la lista y eliminarlos cuando lo desee. Esto ayudará a comprender cómo manejar arreglos en el estado y cómo actualizarlo de manera eficiente.

---

## Proyecto: Lista de Compras Interactiva

Imagina que vas al supermercado y necesitas llevar un control de los productos que compras. En lugar de usar lápiz y papel, quieres una aplicación web sencilla que te permita agregar productos a una lista y eliminarlos cuando ya los has comprado. La aplicación debe ser intuitiva, permitiendo a los usuarios visualizar su lista de compras en tiempo real.

---

## Instrucciones para el workshop/taller:

1. Crea un nuevo proyecto en React o usa un entorno como CodeSandbox.
2. Crea un componente `ListaCompras`.
3. Usa `useState` para manejar el estado de la lista de compras.
4. Agrega un input y un botón para permitir que los usuarios añadan productos.
5. Muestra la lista de productos en pantalla.
6. Agrega un botón en cada producto para eliminarlo de la lista.
---

## Código inicial (Incompleto)

```jsx
import { useState } from "react";

function ListaCompras() {
  // Definir el estado para la lista de compras
  const [productos, setProductos] = useState([]);
  const [nuevoProducto, setNuevoProducto] = useState("");

  // Función para agregar un nuevo producto a la lista
  const agregarProducto = () => {
    if (nuevoProducto.trim() !== "") {
      setProductos([...productos, nuevoProducto]);
      setNuevoProducto("");
    }
  };

  // Función para eliminar un producto de la lista
  const eliminarProducto = (index) => {
    // Completar la lógica para eliminar un producto
  };

  return (
    <div>
      <h2>Lista de Compras</h2>
      <input
        type="text"
        value={nuevoProducto}
        onChange={(e) => setNuevoProducto(e.target.value)}
      />
      <button onClick={agregarProducto}>Agregar</button>
      <ul>
        {productos.map((producto, index) => (
          <li key={index}>
            {producto}
            <button onClick={() => eliminarProducto(index)}>Eliminar</button>
          </li>
        ))}
      </ul>
    </div>
  );
}

export default ListaCompras;
```

## Pistas para completar el código
- La función `eliminarProducto` debe actualizar el estado filtrando el producto correspondiente.
- Usa `setProductos` con el método `.filter()` para excluir el producto seleccionado de la lista.
- Asegúrate de pasar el índice correcto en la función `onClick`.