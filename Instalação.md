# 1. Instalação

Os branchs do projeto serão nomeados da seguinte maneira:

**master** -> Branch principal (versão estável)

**Thiago 1.0 build 1**  -> Atualizações feitas pelo Thiago na versão 1.0 Build 1

**Thiago 1.0 build 2**  -> Atualizações feitas pelo Thiago na versão 1.0 Build 2

**Thiago 1.1 build 1**  -> Atualizações feitas pelo Thiago na versão 1.1 Build 1

**Desenvolvedor x.x build y**  -> Atualizações feitas pelo Desenvolvedor na versão x.x Build y

Lembrando que o master somente o dono do repositório poderá jogar atualizações no branch.

## 1.1 Clonando o projeto

`$ git clone https://github.com/thiagomarques2015/tenebris.git /tenebris`

Depois de clonar o projeto, certifique-se de que você está visualizando o branch master

```git
$ git branch
  front
  Thiago 1.0 build 1
* master
```

## 1.2 Instalando o banco de dados

Importe o banco de dados da pasta **database** para seu gerenciador de banco de dados, utilizando um gerenciador com suporte a MYSQL.

```cmd
bin
=> database <=
src
```

O arquivo dentro dessa pasta é :

```
tenebris2016.sql
```

Importe ele para seu SGBD.

## 1.3 Importando para o Eclipse

Agora o que resta é importar o projeto para seu Eclipse e poder executar normalmente. 

Para fazer isso você precisa ir em:

1. File
1. Import projects from Folder

## 1.4 Requisitos

O projeto precisa de um servidor Tomcat instalado para você poder executar e um gerenciador de banco de dados com suporte a MYSQL. Lembrando que o banco de dados mencionado no passo 1.2 precisa ser importado para rodar corretamente o projeto.

1. Tomcat
2. Mysql