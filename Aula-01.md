# **Aula 1: Introdução ao Desenvolvimento Back-end com TypeScript, Rotas, Requisições, Respostas e Middlewares no Express**

## 🎯 **Objetivos da Aula**

- Compreender a diferença entre **Front-end, Back-end e Fullstack**.
- Introduzir o **TypeScript**, explicando como ele funciona.
- Configurar o ambiente de desenvolvimento (**VS Code, Node.js, TypeScript e dependências**).
- Apresentar o **Express.js**, explicando seu funcionamento e importância.
- Criar o primeiro servidor **com TypeScript e Express.js**.
- Entender **o que são rotas** no Express.
- Compreender o conceito de **requisição e resposta**.
- Aprender a **estrutura de uma rota**.
- Introduzir **middlewares**, entender seu propósito e como usá-los.

---

## 🏗️ **1. O que é Back-end? E como ele se diferencia do Front-end e Fullstack?**

O desenvolvimento de software se divide em três principais áreas:

| Tipo         | O que faz?                                        | Exemplos                                      |
|--------------|--------------------------------------------------|-----------------------------------------------|
| **Front-end** | Interface do usuário, interatividade, estilização | HTML, CSS, JavaScript, React, Vue.js          |
| **Back-end**  | Lógica de negócio, segurança, banco de dados, APIs | Node.js, TypeScript, Express, NestJS          |
| **Fullstack** | Trabalha tanto no front-end quanto no back-end   | Conhece React e Express, por exemplo          |

### 🎭 **Analogia: Restaurante**

- **Front-end** → O garçom e o cardápio (interação com o cliente).
- **Back-end** → A cozinha (processamento dos pedidos).
- **Banco de dados** → O estoque (onde os ingredientes são armazenados).

Nesta UC, vamos nos especializar no **back-end**, garantindo que o "cozinheiro" do sistema funcione corretamente.

---

## 🚀 **2. Introdução ao TypeScript**

### 🔹 **O que é TypeScript?**

TypeScript é um **superset do JavaScript** que adiciona **tipagem estática** e funcionalidades avançadas, ajudando na escrita de código mais seguro e organizado.

### 🔄 **Como o TypeScript funciona? (Transpilação para JavaScript)**

O navegador e o Node.js não entendem TypeScript. Ele precisa ser convertido em JavaScript antes de ser executado. Esse processo é chamado de **transpilação**.

```ts
// Código TypeScript
let nome: string = "Daniel";
console.log(nome);
```

Após ser "transpilado" pelo TypeScript, vira:

```js
// Código JavaScript gerado
var nome = "Daniel";
console.log(nome);
```

Isso significa que podemos usar TypeScript sem medo, pois no final **o código será sempre convertido para JavaScript compatível com qualquer ambiente**.

---

## 🛠 **3. Configuração do Ambiente de Desenvolvimento**

### 📌 **3.1 Instalando Node.js e NPM**

O **Node.js** é um ambiente para rodar JavaScript no servidor. O **NPM (Node Package Manager)** é o gerenciador de pacotes que permite instalar bibliotecas.

🔹 **Passo 1: Baixar e instalar o Node.js**  
Acesse: [https://nodejs.org/](https://nodejs.org/) e baixe a versão **LTS**.

🔹 **Passo 2: Verificar instalação**  
Após instalar, abra o terminal e execute:  
```bash
node -v
npm -v
```
Se aparecer um número de versão, significa que está funcionando corretamente! 🎉

---

### 🖥 **3.2 Instalando e Configurando o VS Code**

🔹 **Baixar o VS Code:**  
[https://code.visualstudio.com/](https://code.visualstudio.com/)

🔹 **Extensões recomendadas:**  
- **TSLint Snippets** → Para manter um código padronizado.
- **Prettier** → Para formatar código automaticamente.
- **Thunder Client** → Para testar APIs sem precisar do `Postman`.
- **Material Icon Theme** → Para melhorar a visualização de arquivos.

---

### 📁 **3.3 Criando o Primeiro Projeto com TypeScript**

1️⃣ **Criar uma pasta para o projeto e acessar ela:**  
```bash
mkdir meu-backend && cd meu-backend
```

2️⃣ **Inicializar um projeto Node.js:**  
```bash
npm init -y
```

3️⃣ **Instalar o TypeScript no projeto:**  
```bash
npm install typescript ts-node-dev @types/node -D
```

4️⃣ **Criar o arquivo de configuração do TypeScript:**  
```bash
npx tsc --init
```

Isso gera um arquivo `tsconfig.json`, que controla a transpilação do TypeScript.

### 🔹 **Explicação do `tsconfig.json`**

Vamos modificar algumas configurações para otimizar o projeto:

```json
{
  "compilerOptions": {
    "target": "ES6",
    "module": "CommonJS",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true
  },
  "include": ["src/**/*.ts"],
  "exclude": ["node_modules"]
}
```

- **`target`**: Define para qual versão do JavaScript o TypeScript vai transpilar.
- **`module`**: Define o sistema de módulos usado (CommonJS para Node.js).
- **`outDir`**: Define onde os arquivos transpilados vão ser salvos.
- **`rootDir`**: Define onde os arquivos TypeScript estão localizados.
- **`strict`**: Ativa verificações mais rígidas no código.
- **`esModuleInterop`**: Habilita a importação de módulos no estilo ES6 para módulos CommonJS.
- **`include`**: Define quais arquivos ou pastas devem ser incluídos da compilação.
- **`exclude`**: Define quais arquivos ou pastas devem ser excluídos da compilação.
---

## 🌐 **4. O que é o Express.js?**

O **Express.js** é um framework minimalista para Node.js que facilita a criação de servidores e APIs.

### ✅ **Por que usar Express?**

- Simples e rápido.
- Permite criar APIs REST de forma fácil.
- Possui um grande ecossistema e comunidade ativa.

---

## 🚀 **5. Criando um Servidor com TypeScript e Express**

### 📌 **5.1 Instalando o Express**

🔹 **Instalar o Express e suas tipagens**:  
```bash
npm install express  
npm install @types/express -D
```

**Mas por que instalamos `@types/express`?**

O Express é escrito em JavaScript, mas estamos usando TypeScript. O pacote `@types/express` fornece os tipos necessários para que o TypeScript entenda o Express corretamente.

---

### 📁 **5.2 Criando a estrutura do projeto**

```
meu-backend/
│── src/
│   ├── server.ts
│── tsconfig.json
│── package.json
```

Agora, vamos criar o arquivo `server.ts`. Aqui estão **duas versões** desse código:

### **Versão 1: `server.ts` sem tipagem explícita**

```ts
import express from 'express';

const app = express();
const PORT = 3000;

// Middleware para permitir que o Express interprete JSON
app.use(express.json());

// Rota GET para a raiz
app.get('/', (req, res) => {
  res.send('🚀 Servidor TypeScript rodando!');
});

// Iniciando o servidor
app.listen(PORT, () => {
  console.log(`🔥 Servidor rodando em http://localhost:${PORT}`);
});
```

### **Versão 2: `server.ts` com tipagem explícita**

```ts
import express, { Application, Request, Response } from 'express';

const app: Application = express();  // Tipando 'app' como 'Application'
const PORT: number = 3000;  // Tipagem da porta como número

// Middleware para permitir que o Express interprete JSON
app.use(express.json());

// Rota GET para a raiz
app.get('/', (req: Request, res: Response): void => {
  res.send('🚀 Servidor TypeScript rodando!');
});

// Iniciando o servidor
app.listen(PORT, (): void => {
  console.log(`🔥 Servidor rodando em http://localhost:${PORT}`);
});
```

### **Diferenças e Importância da Tipagem**

1. **Tipagem de `app` como `Application`**: No TypeScript, a variável `app` é do tipo `express.Application`. Embora o Express funcione corretamente sem tipagem explícita, é uma boa prática tipar a variável `app` como `Application`. Isso ajuda a evitar erros, já que o TypeScript vai fornecer autocompletar e verificações de tipo em todas as operações que você faz com o `app`.

2. **Tipagem de `req` e `res`**: Ao adicionar as tipagens explícitas para `req` (Request) e `res` (Response), você garante que o TypeScript consiga verificar os tipos de dados com os quais está lidando nas rotas. Por exemplo, ele vai verificar se os parâmetros da requisição são compatíveis com o esperado e pode até te avisar sobre erros antes de você rodar o código.

3. **`PORT` tipado como `number`**: Embora o TypeScript consiga inferir o tipo de `PORT` com base no valor atribuído, sempre é uma boa prática tipar explicitamente variáveis, especialmente se o valor de `PORT` for modificado ou se você estiver trabalhando com valores mais complexos. Isso ajuda a evitar bugs e confusões.

---

## 🔥 **6. Como Rodar a Aplicação**

Para rodar o servidor TypeScript com recarga automática durante o desenvolvimento, vamos usar o `ts-node-dev`. O `ts-node-dev` é uma ferramenta que transpila o código TypeScript em tempo real, permitindo que as mudanças sejam refletidas sem precisar reiniciar o servidor manualmente.

🔹 **Rodando a aplicação com `ts-node-dev`**
Execute o seguinte comando para rodar o servidor com `ts-node-dev`:

```bash
npx ts-node-dev src/server.ts
```

Esse comando irá:

1. Rodar o arquivo `server.ts` localizado na pasta `src`.
2. Fazer a transpilação automática do código TypeScript sempre que você fizer uma alteração.
3. Reiniciar o servidor sem precisar de intervenção manual.

---

## 🛫 **7. O que é uma Rota?**

No Express, uma **rota** define como a aplicação responde a uma **requisição HTTP** feita para um **endereço específico**.

### 🛤 **Analogia para entender melhor**

🔹 **Imagine que você está em uma cidade e precisa encontrar um restaurante.** Você abre um mapa (navegador) e pesquisa pelo nome do restaurante (URL). Ao clicar nele, você recebe informações como horário de funcionamento e cardápio (dados da resposta).

> No Express, o caminho que seu pedido segue é definido por **rotas**, e cada uma responde de maneira diferente dependendo do que você solicitar.

---

## 🔄 **8. O que é uma Requisição e uma Resposta?**

Sempre que interagimos com um site ou aplicativo, estamos enviando **requisições** (requests) e recebendo **respostas** (responses).

|           Termo          |                                          O que significa?                                          |
| :----------------------: | :------------------------------------------------------------------------------------------------: |
| **Requisição (Request)** |   É o pedido feito pelo usuário para o servidor. Pode conter dados como um formulário preenchido.  |
|  **Resposta (Response)** | É o que o servidor retorna para o usuário. Pode ser uma mensagem, um arquivo ou até mesmo um erro. |

---

### 🧪 **Exemplo no Express**

```ts
app.get('/saudacao', (req: Request, res: Response): Response => {
  return res.send('Olá, jovem programador!');
});
```

✅ O navegador **faz uma requisição GET para `/saudacao`**.
✅ O servidor **responde com a mensagem "Olá, jovem programador!"**.

---

## 🚦 **9. Como Criar Rotas no Express?**

Aqui está a estrutura básica de uma rota no Express:

```ts
app.metodo('/caminho', (req: Request, res: Response): Response => {
  return res.resposta();
});
```

---

### 🌍 **Principais Métodos HTTP**

|   Método   |            O que faz?            |     Exemplo     |
| :--------: | :------------------------------: | :-------------: |
|   **GET**  |      Busca dados do servidor     |   `/usuarios`   |
|  **POST**  |    Envia dados para o servidor   |   `/usuarios`   |
|   **PUT**  |    Atualiza um recurso inteiro   | `/usuarios/:id` |
|  **PATCH** | Atualiza parcialmente um recurso | `/usuarios/:id` |
| **DELETE** |         Remove um recurso        | `/usuarios/:id` |

---

### 🔧 **PUT vs PATCH – Qual a diferença?**

| Método | Atualiza tudo? | Usado para...             |
| ------ | -------------- | ------------------------- |
| PUT    | Sim            | Substituir todo o recurso |
| PATCH  | Não            | Alterar parte do recurso  |

---

### 📊 **Principais Status HTTP e Seus Significados**

|  Código |      Significado      |               Quando Usar?               |
| :-----: | :-------------------: | :--------------------------------------: |
| **200** |           OK          |    Quando a requisição é bem-sucedida    |
| **201** |        Created        |      Quando um novo recurso é criado     |
| **204** |       No Content      | Sucesso, mas sem resposta (ex: exclusão) |
| **400** |      Bad Request      |          Requisição mal formada          |
| **404** |       Not Found       |        Rota ou recurso não existe        |
| **500** | Internal Server Error |           Deu ruim no servidor           |

---

## 💡 **Exemplos Práticos com Dados**

```ts
// /usuarios/:id => Parâmetros de rota
app.get('/usuarios/:id', (req: Request, res: Response): Response => {
  const id = req.params.id;
  return res.send(`Usuário de ID: ${id}`);
});

// /buscar?termo=javascript => Query string
app.get('/buscar', (req: Request, res: Response): Response => {
  const termo = req.query.termo;
  return res.send(`Buscando por: ${termo}`);
});

// JSON no corpo (body)
app.post('/dados', (req: Request, res: Response): Response => {
  const { nome } = req.body;
  return res.send(`Nome recebido: ${nome}`);
});
```

---

## 🛠 **Exemplo completo com todas as rotas básicas**

```ts
import express, { Application, Request, Response } from 'express';

const app: Application = express();
const PORT: number = 3000;

app.use(express.json());

// 🔹 GET
app.get('/usuarios', (req: Request, res: Response): Response => {
  return res.status(200).json({ mensagem: 'Lista de usuários' });
});

// 🔹 POST
app.post('/usuarios', (req: Request, res: Response): Response => {
  const { nome } = req.body;
  if (!nome) return res.status(400).json({ mensagem: 'Nome é obrigatório!' });
  return res.status(201).json({ mensagem: `Usuário ${nome} criado com sucesso!` });
});

// 🔹 PUT
app.put('/usuarios/:id', (req: Request, res: Response): Response => {
  return res.status(200).json({ mensagem: 'Usuário atualizado completamente!' });
});

// 🔹 PATCH
app.patch('/usuarios/:id', (req: Request, res: Response): Response => {
  return res.status(200).json({ mensagem: 'Usuário atualizado parcialmente!' });
});

// 🔹 DELETE
app.delete('/usuarios/:id', (req: Request, res: Response): Response => {
  const { id } = req.params;
  if (!id) return res.status(400).json({ mensagem: 'ID não enviado' });
  return res.status(204).send(); // Sem conteúdo
});
```

---

## 🏗 **10. O que é um Middleware?**

Um **middleware** é uma função que roda **entre** a requisição e a resposta. Ele pode:

✔️ Modificar ou validar a requisição   
✔️ Bloquear ou liberar o acesso a certas rotas   
✔️ Adicionar logs, cabeçalhos, etc.    

---

### 🧙 **Analogias para facilitar**  

🔹 **O porteiro do seu prédio:** Antes de entrar, ele pode verificar se você é um morador ou um visitante.  

🔹 **Gandalf na ponte de Khazad-dûm (Senhor dos Anéis):**

  - Ele analisa quem está tentando passar *(requisição)*.  
  - Se for um membro da `Sociedade do Anel`, ele permite a passagem *(`next()`)*.  
  - Se for um `Balrog` *(requisição errada)*, ele bloqueia o caminho *(`res.status(403)` - acesso negado)*.

<div align="center">
    <img src="https://media.tenor.com/uUnfd6BfpEgAAAAC/you-shall-not-pass.gif" alt="Gandalf falando You Shall Not Pass">
    <p>
        Fonte: <em><a href="https://ar.inspiredpencil.com/pictures-2023/gandalf-you-shall-not-pass-gif" target="_blank">https://ar.inspiredpencil.com/pictures-2023/gandalf-you-shall-not-pass-gif</a></em>
    </p>
</div>

```ts
const porteiroMiddleware = (req: Request, res: Response, next: NextFunction) => {
  console.log(`📢 Requisição recebida em: ${req.url}`);
  next(); // Libera a requisição para seguir
};

app.use(porteiroMiddleware); // Middleware global
```

---

## ❌ **Rota 404 para caminhos inválidos**

```ts
app.use((req: Request, res: Response): Response => {
  return res.status(404).json({ mensagem: 'Rota não encontrada!' });
});
```

---

# 🏆 **Recapitulando**

✅ Aprendemos as diferenças entre **Front-end, Back-end e Fullstack**.   
✅ Compreendemos o que é **TypeScript e como ele funciona**.   
✅ Configuramos **o ambiente de desenvolvimento (VS Code, Node.js, TypeScript)**.   
✅ Criamos um servidor usando **Express.js e TypeScript**, com e sem tipagem explícita.   
✅ Aprendemos a rodar o servidor com **`ts-node-dev`** para um desenvolvimento mais ágil.   
✅ Entendemos **requisições, respostas e rotas** no Express.    
✅ Aprendemos **os métodos HTTP mais comuns**.    
✅ Diferenciamos **PUT vs PATCH**.    
✅ Usamos e entendemos **middlewares** com analogias.    
✅ Criamos rotas práticas e exercícios para fixar.    
✅ Implementamos uma **rota fallback 404**.    

---

# 🎯 **Exercícios**

1️⃣ Tente criar uma nova rota no servidor que retorne seu nome.  
2️⃣ Experimente mudar a porta do servidor.  
3️⃣ Implemente as seguintes rotas no servidor:

## `GET /`

* Resposta: `"Servidor está funcionando perfeitamente 🚀"`

## 📍 `GET /meunome`

* Resposta: `"Olá, meu nome é [Seu Nome]!"`
  *(Substitua `[Seu Nome]` pelo seu nome real.)*

4️⃣ **Crie uma rota GET `/sobre` que retorna JSON com seu nome, idade e descrição.**

5️⃣ **Adicione um middleware que registre a hora exata da requisição no console.**

```
Requisição feita em: 2025-02-17T18:30:12.345Z
```

6️⃣ **Crie uma rota POST `/comentarios` que recebe JSON com "texto".**

* Retorne 400 se estiver vazio
* Retorne 201 se recebido corretamente

7️⃣ **Crie uma rota DELETE `/comentarios/:id`**

* Retorne 204 ao excluir
* Retorne 400 se o ID não for enviado

8️⃣ (**Desafio bônus**) **Crie um middleware que bloqueie requisições feitas entre 00h e 06h.**
