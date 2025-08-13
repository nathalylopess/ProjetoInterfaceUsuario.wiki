# Hooks
Em React, Hooks são funções que permitem utilizar state e outros recursos do React em componentes funcionais, antes restritos a componentes de classe. 
## useEffect

Como funciona a execução do useEffect:

1. Quando o array de dependências está vazio ([]), o código dentro do useEffect será executado uma única vez, logo após o componente ser exibido na tela pela primeira vez.
   * Isso acontece no momento em que o componente é montado (quando ele "nasce" no React).

2. Se o array tiver uma ou mais variáveis dentro, o useEffect será executado toda vez que qualquer uma dessas variáveis mudar de valor.
   * Nesse caso, ele roda tanto na primeira montagem do componente quanto nas atualizações em que essas variáveis mudarem.

3. Se não colocarmos o array de dependências, o useEffect será executado toda vez que o componente renderizar, o que pode causar execuções repetidas desnecessárias.

```bash

// Executa só uma vez, quando o componente aparece
useEffect(() => {
  console.log("Montou!");
}, []);

// Executa sempre que 'contador' mudar
useEffect(() => {
  console.log(`Contador mudou para ${contador}`);
}, [contador]);

// Executa sempre que renderizar (não recomendado na maioria dos casos)
useEffect(() => {
  console.log("Renderizou!");
});
```

### Exemplo de Código

```bash
useEffect(() => {
  const fetchUsuarios = async () => {
    try {
      const response = await fetch('https://jsonplaceholder.typicode.com/users'); 
      const data = await response.json(); 
      setUsuarios(data); 
    } catch (error) {
      console.error("Erro ao buscar usuários:", error);
    }
  }

  fetchUsuarios();
}, [id])

```

* `fetch` é uma função nativa do JavaScript para fazer requisições HTTP (para APIs, páginas web, etc).
* `await` faz o código esperar até a requisição ser concluída e retornar uma resposta.
* `response.json()` lê o conteúdo da resposta e converte o corpo para JSON, também uma promessa, por isso await.
* `setUsuarios(data)` atualiza o estado do componente com os dados que vieram da API.