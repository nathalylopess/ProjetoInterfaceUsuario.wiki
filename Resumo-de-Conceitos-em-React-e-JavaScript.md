# Resumo de Conceitos em React e JavaScript

> Um guia prático com exemplos para iniciantes no React, usando hooks, manipulação de listas, componentes e estilos.

---

## 1. Componentes

Um componente é uma função que retorna elementos JSX. Ele representa uma **parte reutilizável da interface**.

```jsx
function Saudacao() {
  return <h1>Olá, mundo!</h1>;
}
```

---

## 2. Módulos

Quando você exporta um componente, ele se torna um **módulo**, podendo ser importado em outros arquivos.

```jsx
// Saudacao.js
export default function Saudacao() {
  return <h1>Oi!</h1>;
}
```

```jsx
// App.js
import Saudacao from './Saudacao';
```

---

## 3. `useState` – Gerenciamento de Estado

O hook `useState` permite armazenar valores que mudam com o tempo.

```jsx
const [contador, setContador] = useState(0);

<button onClick={() => setContador(contador + 1)}>Aumentar</button>
```

---

## 4. `.map()` – Renderizando Listas

`map()` percorre um array e retorna um novo array. No React, usamos para **renderizar listas**:

```jsx
const frutas = ["Maçã", "Banana", "Uva"];

<ul>
  {frutas.map((fruta, index) => (
    <li key={index}>{fruta}</li>
  ))}
</ul>
```

---

## 5. `.filter()` – Filtrando Listas

`filter()` retorna um novo array com itens que satisfazem uma condição.

```jsx
const nomes = ["Ana", "Bruno", "Amanda"];
const apenasComA = nomes.filter(nome => nome.startsWith("A")); // ["Ana", "Amanda"]
```

---

## 6. Arrays

Arrays são estruturas que armazenam listas de valores.

```js
const numeros = [1, 2, 3];
const dobro = numeros.map(n => n * 2); // [2, 4, 6]
```

---

## 7. `style` Inline

Você pode aplicar estilos diretamente nos elementos JSX com um objeto:

```jsx
<p style={{ color: 'blue', fontWeight: 'bold' }}>Texto em azul</p>
```

---

## 8. Tags, Classes e IDs

* **Tags**: elementos HTML (`<div>`, `<p>`, `<ul>`, etc).
* **ClassName**: para aplicar estilos com CSS.
* **id**: identificador único.

```jsx
<div id="cabecalho" className="titulo">Bem-vindo</div>
```

---

## 9. Props

Props são **valores passados para um componente** como argumentos.

```jsx
function Saudacao({ nome }) {
  return <h1>Olá, {nome}!</h1>;
}

<Saudacao nome="Maria" />
```

---

## 10. Children

`children` representa o **conteúdo filho** passado para um componente.

```jsx
function Caixa({ children }) {
  return <div className="caixa">{children}</div>;
}

<Caixa>
  <p>Conteúdo dentro da caixa</p>
</Caixa>
```

---

## 11. Módulos de Hook

Hooks como `useState` e `useEffect` vêm do módulo `react`.

```jsx
import { useState, useEffect } from "react";
```

---

## 12. Boas Práticas com `key`

Sempre use uma `key` única ao renderizar listas. Evita bugs no React.

```jsx
{lista.map((item, index) => (
  <li key={index}>{item}</li>
))}
```

---

## 13. Imutabilidade

Nunca modifique o estado diretamente. Use funções como `map` ou `filter`.

```js
// Errado:
lista.push(novoItem);

// Certo:
setLista([...lista, novoItem]);
```

---

## 14. Resetando Inputs

Depois de enviar um valor, limpe o campo:

```jsx
<input value={tarefa} onChange={(e) => setTarefa(e.target.value)} />
<button onClick={() => { setLista([...lista, tarefa]); setTarefa(""); }}>Adicionar</button>
```

---

## Exemplo Completo

```jsx
import { useState } from "react";

export default function ListaTarefas() {
  const [tarefa, setTarefa] = useState("");
  const [lista, setLista] = useState([]);

  function adicionar() {
    if (tarefa) {
      setLista([...lista, tarefa]);
      setTarefa("");
    }
  }

  function remover(index) {
    setLista(lista.filter((_, i) => i !== index));
  }

  return (
    <div>
      <h2>Minhas Tarefas</h2>
      <input
        type="text"
        value={tarefa}
        onChange={(e) => setTarefa(e.target.value)}
      />
      <button onClick={adicionar}>Adicionar</button>

      <ul>
        {lista.map((item, index) => (
          <li key={index}>
            {item}
            <button onClick={() => remover(index)}>Remover</button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

# Condições e Estruturas Condicionais em React 

No React (e no JavaScript em geral), controlamos o que vai aparecer na interface usando condições.

---

### 1. if antes do return

Use quando precisa escolher entre retornar um componente inteiro:

```jsx
if (logado) {
  return <h2>Bem-vindo(a) de volta!</h2>;
}

return <button onClick={() => setLogado(true)}>Entrar</button>;
``` 

### 2. Operador ternário (? :)

Bom para expressões curtas e simples:

```jsx
<p>{logado ? "Bem-vindo(a)!" : "Você precisa logar."}</p>
``` 

### 3. Operador &&

Útil quando só quer renderizar algo se a condição for verdadeira:

```jsx
{logado && <button>Sair</button>}
```

### 4. if/else em funções auxiliares

Para lógica mais complexa com vários casos:

```jsx
function exibirMensagem(idade) {
  if (idade < 18) return "Menor de idade";
  else if (idade < 60) return "Adulto";
  return "Idoso";
}

<p>{exibirMensagem(idade)}</p>
``` 



