Esse guia apresenta a instalação da ferramenta no ambiente de desenvolvimento local.

<details>
<summary><b>Ambiente de desenvolvimento local</b></summary>

### 📋 Requisitos
- [NodeJS v18.3.0 LTS / NPM v8.11](https://nodejs.org/pt-br/download/) (recomenda-se fortemente a utilização do [NVM](https://github.com/nvm-sh/nvm) para gerenciar facilmente as versões do NodeJS)
- [Yarn](https://yarnpkg.com/getting-started/install)
- Credenciais do Firebase (siga as instruções no guia de instalação abaixo para gerar as credenciais)

### 🔧 Instalação
- Clone o repositório
```sh
git clone https://github.com/intrig-unicamp/paths-viewer.git
cd paths-viewer # entre na pasta onde foi feito o clone
```

- Configure as credenciais do Firebase de acordo com [esse guia](//github.com/intrig-unicamp/paths-viewer/wiki/Gerar-as-Credenciais-do-Firebase)

- (se utilizar _NVM_): Configure a versão NodeJS correspondente
```sh
nvm install
nvm use # necessário executar sempre que for iniciar o projeto
```

- Instale as dependências do projeto
```sh
yarn install
```

- Inicie o projeto no modo desenvolvedor
```sh
yarn dev
```
Por padrão, a interface deverá iniciar no endereço [http://localhost:3000](http://localhost:3000).

</details>

# Scripts
- `yarn dev`\
    Executa o projeto no modo de desenvolvimento. Abra o endereço [http://localhost:3000](http://localhost:3000) no navegador para usar o projeto localmente.

    A página vai recarregar a medida que os arquivos do projeto forem atualizados.\
    Eventuais erros e avisos de _linting_ são reportados no console.

- `yarn build`\
    Realiza o _bundle_ e otimização da aplicação para produção na pasta `build`.

- `yarn start`\
    Serve a aplicação compilada na pasta `build` no endereço [http://localhost:3000](http://localhost:3000).

    Mudanças no código não disparam atualizações no código compilado. É necessário executar `yarn build` com sucesso antes desse comando.
