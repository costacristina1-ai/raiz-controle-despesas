# 🌿 Raiz | Controle de Despesas

Aplicativo mobile desenvolvido em React Native para o gerenciamento e organização de despesas pessoais.

## Sobre o projeto

O Raiz é um aplicativo desenvolvido com o objetivo de facilitar o controle de despesas pessoais. Por meio dele, o usuário pode cadastrar, visualizar, editar e excluir despesas, informando a descrição, o valor e a data de cada lançamento.

As informações são armazenadas no Firebase Realtime Database, permitindo que os dados permaneçam salvos mesmo após o fechamento do aplicativo.

O projeto foi desenvolvido como parte das atividades acadêmicas do curso Técnico em Informática integrado ao Ensino Médio do Instituto Federal de Educação, Ciência e Tecnologia de São Paulo (IFSP), Campus Araraquara.

## Integrantes

- **Beatriz Cristina Costa - Turma A**
- **Pietra Emanuelli Izaias Raihm - Turma B**

**Turma:** 4º Info 1 
**Instituição:** IFSP – Campus Araraquara  
**Ano:** 2026

## Tecnologias utilizadas

As principais tecnologias e ferramentas utilizadas no desenvolvimento foram:

- **React Native:** desenvolvimento da interface mobile.
- **Expo:** ambiente de desenvolvimento e execução do aplicativo.
- **JavaScript:** linguagem de programação utilizada.
- **Firebase Realtime Database:** armazenamento dos dados.
- **Axios:** realização de requisições HTTP para comunicação com o banco de dados.
- **Context API:** gerenciamento e compartilhamento dos dados entre os componentes.
- **FlatList:** exibição da lista de despesas cadastradas.

## Funcionalidades

O aplicativo possui as seguintes funcionalidades:

- Cadastro de despesas com descrição, valor e data.
- Visualização das despesas cadastradas.
- Edição de despesas existentes.
- Exclusão de despesas.
- Listagem dos registros utilizando FlatList.
- Validação dos dados preenchidos no formulário.
- Exibição de indicadores de carregamento.
- Apresentação de mensagens de erro em caso de falhas nas operações.
- Armazenamento e recuperação das informações por meio do Firebase Realtime Database.

## Pré-requisitos

Para executar o projeto, é necessário ter instalado:

- Node.js.
- npm (gerenciador de pacotes do Node.js).
- Expo Go em um dispositivo móvel ou um emulador Android/iOS.
- Git, caso queira clonar o repositório.

## Instalação

Entre na pasta do projeto:

```bash
npm install
```

```bash
npm run android
```

Será exibido um QR Code no terminal ou no navegador. Utilize o aplicativo Expo Go para escaneá-lo e abrir o projeto no dispositivo móvel.

Também é possível executar o aplicativo em um emulador, utilizando as opções disponibilizadas pelo Expo.

## Armazenamento dos dados

O projeto utiliza o **Firebase Realtime Database** para armazenar as despesas cadastradas.

A comunicação entre o aplicativo e o banco de dados é realizada por meio da biblioteca Axios, utilizando requisições HTTP.

As principais operações são:

- **POST:** utilizado para cadastrar uma nova despesa.
- **GET:** utilizado para recuperar as despesas armazenadas.
- **PUT:** utilizado para atualizar os dados de uma despesa existente.
- **DELETE:** utilizado para excluir uma despesa.

Os registros são armazenados no caminho `/expenses` do banco de dados.

## Organização e arquitetura do projeto

O código foi organizado em arquivos responsáveis pelas telas, componentes, gerenciamento de estado e comunicação com o banco de dados.

O **Context API** é utilizado para centralizar o gerenciamento das despesas, permitindo que diferentes componentes acessem e atualizem as informações compartilhadas.

A comunicação com o Firebase está concentrada no arquivo `util/http.js`, responsável pelas funções de cadastro, consulta, atualização e exclusão dos registros.

O fluxo de funcionamento ocorre da seguinte maneira:

1. O aplicativo recupera as despesas armazenadas no Firebase.
2. As informações são disponibilizadas pelo Context API.
3. As telas e os componentes acessam os dados compartilhados.
4. O usuário pode preencher o formulário para cadastrar ou editar uma despesa.
5. Os dados passam por validações antes de serem enviados.
6. As alterações são enviadas ao Firebase por meio de requisições HTTP.
7. O estado do aplicativo é atualizado para refletir as alterações realizadas.

## Diário de depuração

Durante o desenvolvimento do aplicativo, foram realizados testes para identificar e investigar problemas relacionados ao cadastro de despesas e à comunicação com o Firebase Realtime Database.

### Problema 1: Falha ao cadastrar despesas e identificar a origem do erro

**Problema identificado:**

Ao tentar cadastrar uma nova despesa pelo aplicativo, era exibida uma mensagem informando que não foi possível salvar os dados.

**Mensagem apresentada:**

"Ops, deu ruim! Não consegui salvar os dados. Tente de novo."

**Causa investigada:**

O aplicativo utiliza uma requisição HTTP do tipo POST para enviar as informações ao Firebase Realtime Database. Durante os testes, foi verificado que o endereço do banco permitia realizar consultas, porém o caminho `/expenses` retornava `null`, indicando que ainda não havia despesas cadastradas.

Também foi identificado que o tratamento de erros utilizava uma mensagem genérica no bloco `catch`, dificultando a identificação da causa específica da falha.

**Processo de depuração:**

Foram verificadas as configurações de leitura e escrita do Firebase, o endereço utilizado para a conexão e a função responsável pelo envio dos dados. Também foi analisado o tratamento de exceções para compreender por que a interface apresentava sempre a mesma mensagem.

**Solução investigada:**

Foi proposta a melhoria do tratamento de erros para apresentar informações mais específicas durante os testes, facilitando a identificação de possíveis falhas na comunicação com o banco de dados.

## Limitações do projeto

- O aplicativo não possui sistema de autenticação de usuários.
- É necessária uma conexão com a internet para realizar as operações no Firebase.
- O projeto possui finalidade acadêmica e apresenta funcionalidades básicas de controle de despesas pessoais.
