# API-SocialMedia

## Breve Descrição
A principal função deste programa é simular uma rede social básica, onde os usuários podem criar publicações de texto. As principais funções incluem:

- Criação, leitura, atualização e exclusão de usuários e publicações.
- Seguir e deixar de seguir outros usuários.
- Buscar usuários seguidos e seguidores.
- Atualização de senhas.
- Buscar publicações de usuários seguidos.
- Curtir publicações.

O programa é concebido para atender principalmente desenvolvedores interessados em criar e entender o funcionamento de uma rede social simples. É uma prova de conceito completa, servindo tanto como ferramenta utilitária quanto como base para futuros desenvolvimentos. 

## Visão de Projeto

### Cenário Positivo 1
Ana é uma desenvolvedora que quer criar uma rede social simples para um projeto pessoal. Ela utiliza a API-SocialMedia para rapidamente configurar uma aplicação onde os usuários podem se cadastrar, seguir uns aos outros e criar publicações de texto. Ela realiza testes e vê que todas as funcionalidades de CRUD e interações sociais estão funcionando conforme esperado. Satisfeita, ela decide adicionar mais funcionalidades específicas para seu projeto.

### Cenário Positivo 2
Carlos é um estudante de ciência da computação que deseja entender como uma rede social básica funciona. Ele baixa o projeto API-SocialMedia, lê a documentação e consegue rodar a aplicação localmente. Ele experimenta criar contas de usuário, seguir outros usuários e fazer publicações. Com isso, ele aprende sobre rotas, controladores, modelos e repositórios em uma aplicação prática.

### Cenário Negativo 1
Julia, uma usuária da API-SocialMedia, tenta fazer uma busca de usuários em uma base de dados muito grande. Devido à falta de otimização na query de busca, a resposta é extremamente lenta, levando mais de um minuto para retornar resultados. Julia percebe que a implementação atual não suporta bem grandes volumes de dados e decide que precisará otimizar as consultas antes de usar em produção.

### Cenário Negativo 2
Pedro quer usar a API-SocialMedia em um ambiente de produção seguro. No entanto, ele percebe que as implementações de segurança e autenticação são básicas e não seguem todas as melhores práticas de segurança para aplicações web. Ele encontra falhas como a ausência de encriptação de dados sensíveis e decide que precisa investir tempo em reforçar a segurança antes de colocar a aplicação no ar.

## Documentação Técnica do Projeto

### Especificação de Requisitos Funcionais

### Funcionalidades de Usuários
1. **Registro de Usuário**: 
   - Permitir que novos usuários se cadastrem na aplicação fornecendo nome, email e senha.
2. **Autenticação de Usuário**: 
   - Permitir que usuários registrados façam login com email e senha.
   - Gerar e validar tokens de autenticação para sessões de usuário.
3. **CRUD de Usuários**: 
   - Permitir a criação, leitura, atualização e exclusão de perfis de usuário.
4. **Seguir e Deixar de Seguir Usuários**: 
   - Permitir que um usuário siga e deixe de seguir outros usuários.
5. **Busca de Usuários Seguidos**: 
   - Permitir que um usuário visualize a lista de usuários que está seguindo.
6. **Busca de Seguidores**: 
   - Permitir que um usuário visualize a lista de seus seguidores.
7. **Atualização de Senha**: 
   - Permitir que usuários atualizem suas senhas.

### Funcionalidades de Publicações
1. **CRUD de Publicações**: 
   - Permitir a criação, leitura, atualização e exclusão de publicações de texto.
2. **Busca de Publicações**: 
   - Permitir que um usuário busque publicações feitas pelos usuários que está seguindo.
3. **Curtir Publicações**: 
   - Permitir que um usuário curta publicações de outros usuários.

## Especificação de Requisitos Não-Funcionais

### Desempenho
1. **Tempo de Resposta**: 
   - As operações de busca e CRUD devem ter um tempo de resposta inferior a 2 segundos para a maioria das consultas.
2. **Escalabilidade**: 
   - A aplicação deve suportar um grande número de usuários simultâneos sem degradação significativa do desempenho.

### Segurança
1. **Proteção de Dados**:
   - Todas as informações sensíveis, como senhas, devem ser armazenadas de forma segura utilizando hashing e salting.
2. **Autenticação e Autorização**: 
   - Implementar autenticação robusta utilizando tokens JWT.
   - Garantir que apenas usuários autenticados possam acessar determinadas rotas e funcionalidades.

### Usabilidade
1. **Interface Intuitiva**: 
   - A API deve ter uma documentação clara e endpoints intuitivos para facilitar o uso por desenvolvedores.
2. **Mensagens de Erro**: 
   - Fornecer mensagens de erro claras e úteis para facilitar a correção de problemas por parte dos usuários.

### Manutenibilidade
1. **Código Modular**: 
   - O código deve ser escrito de forma modular, com separação clara entre diferentes camadas (ex.: controladores, modelos, repositórios).
2. **Comentários e Documentação**: 
   - Incluir comentários explicativos no código e manter uma documentação atualizada para facilitar futuras manutenções e desenvolvimentos.

### Compatibilidade
1. **Suporte a Diferentes Ambientes**: 
   - A aplicação deve ser compatível com os principais navegadores e sistemas operacionais.
2. **Integração com Banco de Dados**: 
   - Garantir que a aplicação possa se integrar facilmente com os bancos de dados mais comuns (ex.: PostgreSQL, MySQL).

## Descrição de Arquitetura

### Arquitetura da Aplicação
- **Estrutura de API Rest**: A aplicação é construída seguindo os princípios da arquitetura REST, com endpoints bem definidos para as operações de CRUD e interações de usuário.
- **Banco de Dados**: Utiliza MySQL como sistema de gerenciamento de banco de dados relacional para armazenar informações de usuários e publicações.

### Componentes Principais
1. **Modelos**: Representam as entidades principais (Usuários, Publicações) e suas relações no banco de dados.
2. **Controladores**: Gerenciam a lógica de negócio e manipulam as requisições HTTP.
3. **Repositórios**: Interagem diretamente com o banco de dados para realizar operações de CRUD.
4. **Middleware**: Inclui autenticação, autorização e outras funções intermediárias para processamento de requisições.
5. **Rotas**: Definem os endpoints da API e mapeiam as requisições para os controladores correspondentes.
6. **Configuração**: Gerencia as configurações da aplicação, incluindo parâmetros de conexão com o banco de dados e configurações de segurança.

### Tecnologias Utilizadas
- **Linguagem de Programação**: Golang
- **Banco de Dados**: MySQL

### Instruções de Instalação e Uso
1. Clone o repositório.
2. Configure o banco de dados e armazene as informações no arquivo de configuração.
3. Rode a aplicação com `go run main.go`.
4. Acesse a aplicação em `http://localhost:5000/swagger` ou utilize softwares como Postman para envio de requisições para a API.


## Exemplo de requisição


Tarefa A: Obtenção de Todos os Usuários Cadastrados:
  Passo 1: Criação de um usuário
    - Endpoint: `/users`
    - Método: POST
    - Corpo da Requisição:
      ```json
      {
        "name": "Nome do Usuário",
        "email": "usuario@example.com",
        "password": "senha123"
      }
      ```
    - Envie a requisição e aguarde a confirmação de criação do usuário.

  Passo 2: Fazer login com email e senha do usuário
    - Endpoint: `/login`
    - Método: POST
    - Corpo da Requisição:
      ```json
      {
        "email": "usuario@example.com",
        "password": "senha123"
      }
      ```
    - Envie a requisição e aguarde a resposta contendo o token de autenticação.

  Passo 3: Utilizar o token no campo de autorização para verificação do usuário
    - Copie o token recebido na resposta do login.
    - Nos próximos endpoints que requerem autenticação, adicione o token no header da requisição:
      ```
      Authorization: Bearer <seu_token_aqui>
      ```

  Passo 4: Acessar o endpoint para obter todos os usuários
    - Endpoint: `/user`
    - Método: GET
    - Adicione o header de autorização com o token:
      ```
      Authorization: Bearer <seu_token_aqui>
      ```
    - Envie a requisição e aguarde a resposta contendo a lista de todos os usuários cadastrados.

  >>> Se houver diferentes maneiras de realizar a Tarefa A, descreva cada uma delas.
  >>> E se em certos contextos, uma alternativa for melhor que outra, informe e explique.

  Exceções ou potenciais problemas:
  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  Se [Condição Prevista C1: o usuário não for criado]
     {
     Então faça: Verifique se todos os campos obrigatórios foram preenchidos corretamente e tente novamente. Verifique também se o email já não está cadastrado.
     ou
     É porque: O email já pode estar em uso ou os dados fornecidos estão incorretos.
     } 
  
  Se [Condição Prevista C2: as credenciais de login estiverem incorretas]
     {
     Então faça: Verifique se o email e a senha fornecidos estão corretos. Tente novamente.
     ou
     É porque: As credenciais fornecidas não correspondem a um usuário registrado.
     }

  Se [Condição Prevista C3: o token de autenticação for inválido ou expirar]
     {
     Então faça: Faça login novamente para obter um novo token de autenticação.
     ou
     É porque: O token pode ter expirado ou sido invalidado.
     }

  Se [Condição Prevista C4: a requisição para obter todos os usuários falhar]
     {
     Então faça: Verifique se o token de autenticação está correto e válido. Verifique também se você possui permissões adequadas para acessar este endpoint.
     ou
     É porque: O token pode estar inválido ou você pode não ter permissões suficientes para acessar este recurso.
     }

>>> Repita a estrutura do Guia acima para cada tarefa e função básica.

OBS: O usuário precisa estar autenticado para fazer as requisições, portanto verifique se o token é válido e se o usuário está autenticado.

