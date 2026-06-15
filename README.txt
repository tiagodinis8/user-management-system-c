 Sistema de Gestão de Utilizadores em C

 Objetivo

Este projeto académico foi desenvolvido em linguagem C com o objetivo de praticar conceitos fundamentais de programação estruturada, manipulação de ficheiros e gestão de dados em ambiente de terminal.

A aplicação permite registar, listar, procurar, autenticar e remover utilizadores, utilizando um ficheiro local para guardar a informação de forma persistente.

 Funcionalidades

 Registo de novos utilizadores
 Início de sessão com username e password
 Listagem de utilizadores registados
 Pesquisa de utilizadores por username
 Remoção de utilizadores
 Armazenamento de dados em ficheiro local
 Interface simples através de menu em terminal

 Tecnologias utilizadas

 Linguagem C
 Manipulação de ficheiros
 Estruturas
 Strings
 Ciclos e condições
 Terminal

 Estrutura de dados

Cada utilizador é representado através de uma estrutura em C contendo os seguintes campos:

typedef struct {
    int id;
    char username[50];
    char password[50];
    char email[100];
} Utilizador;

 Como executar

Compilar o programa:

bash
gcc main.c -o sistema_utilizadores

Executar:

bash
./sistema_utilizadores


Em Windows:

bash
gcc main.c -o sistema_utilizadores.exe
sistema_utilizadores.exe

 Exemplo de utilização

===== Sistema de Gestao de Utilizadores =====
1. Registar utilizador
2. Iniciar sessao
3. Listar utilizadores
4. Procurar utilizador
5. Remover utilizador
6. Sair


 Competências desenvolvidas

Este projeto permitiu consolidar conhecimentos em programação C, nomeadamente na utilização de estruturas, manipulação de strings, leitura e escrita em ficheiros, criação de menus interativos e implementação de lógica de autenticação básica.

Além disso, o projeto introduz conceitos relevantes para áreas como sistemas, desenvolvimento de software e cibersegurança, especialmente na gestão de utilizadores e validação de credenciais.

 Limitações

Este projeto tem fins académicos e não deve ser utilizado como sistema de autenticação real. As passwords são armazenadas em texto simples, o que não é seguro em contexto profissional.

 Possíveis melhorias futuras

 Encriptação ou hashing de passwords
 Validação de email
 Verificação de usernames duplicados
 Separação do código em vários ficheiros `.c` e `.h`
 Criação de níveis de permissão, como utilizador e administrador
 Melhor tratamento de erros
