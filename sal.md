
# Métodos de Arrays en JavaScript: `push()`, `pop()` y `unshift()`

##  `push()`
- Agrega uno o varios elementos al **final** del array.  
- **Modifica** el array original.  
- Devuelve la **nueva longitud** del array.  

```javascript
let frutas = ["manzana", "pera"];
frutas.push("naranja");
console.log(frutas); // ["manzana", "pera", "naranja"]
```

---

##  `pop()`
- Elimina el **último** elemento del array.  
- **Modifica** el array original.  
- Devuelve el **elemento eliminado**.  
- Si el array está vacío, devuelve `undefined`.  

```javascript
let colores = ["rojo", "azul", "verde"];
let eliminado = colores.pop();
console.log(colores);   // ["rojo", "azul"]
console.log(eliminado); // "verde"
```

---

##  `unshift()`
- Agrega uno o varios elementos al **inicio** del array.  
- **Modifica** el array original.  
- Devuelve la **nueva longitud** del array.  

```javascript
let numeros = [2, 3, 4];
numeros.unshift(1);
console.log(numeros); // [1, 2, 3, 4]
```

---

