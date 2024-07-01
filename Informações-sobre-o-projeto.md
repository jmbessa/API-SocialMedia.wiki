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

### Descrição de Arquitetura
- Arquitetura baseada em MVC (Model-View-Controller).
- Utilização de repositórios para acesso a dados.
- Middleware para autenticação e segurança.

### Modelo Funcional
- Modelos para usuários e publicações.
- Controladores para gerenciar as rotas e lógica de negócio.
- Repositórios para interagir com o banco de dados.

### Sobre o Código
- Código escrito em [linguagem utilizada].
- Comentários em linha para explicar funcionalidades críticas.
- Utilização de diretivas de compilação onde necessário.

### Instruções de Instalação e Uso
1. Clone o repositório.
2. Instale as dependências com `npm install` (ou o gerenciador de pacotes equivalente).
3. Configure o banco de dados no arquivo de configuração.
4. Rode a aplicação com `npm start`.
5. Acesse a aplicação em `http://localhost:3000`.

