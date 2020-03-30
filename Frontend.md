## React.js

### Criar projeto 
~~~bash 
cd..
npx create-react-app frontend #cria um projet
cd frontend
npm start
~~~

### Servidor
~~~bash 
npm start #porta 3000
serve -s build #porta 5000
~~~


### Icones para React
~~~bash 
cd frontend
npm install react-icons
~~~

### Router no React
~~~bash 
cd frontend
npm install react-router-dom
~~~

### Cliente HTTP
~~~bash 
cd frontend
npm install axios
~~~

---

### Conceitos 
* Limpeza de Componente
* JavaScript XML (JSX) 

#### Propriedades (`props`)
~~~javascript
export default function App() {
  return (
    <Header title="Semana"></Header>
  );
}

export default function Header(props) {
    return (
        <header>
            <h1> {props.title} </h1>
        </header>
    );
}
~~~    
##### `childen`
~~~javascript
export default function App() {
return (
    <Header> Semana OmniStack </Header>
);
}

export default function Header(props) {
    return (
        <header>
            <h1> {props.childen} </h1>
        </header>
    );
}
~~~  

* Estado
* Imutabilidade

### Configuração 
* Página de login
* Configuração de rotas
* ONGs
    * Cadastro
    * Listagem
    * cadastrar casos
* Conectar aplicação à API