Feita a instalação correta do Git, resta configurá-lo de maneira adequada. Para isso algumas etapas são realizadas.

> Caso seu sistema operacional seja *Windows*, opte por fazer essas configurações no terminal fornecido com a instalação do Git, o Git Bash, para evitar erros.
> Basta digitar Git Bash no menu iniciar e abrir o terminal.

> Aqui serão listadas apenas as configurações principais, mas existem muito mais configurações a serem feitas, caso o usuário deseje.

Para mais detalhes siga:

[1.6 Getting Started - First-Time Git Setup](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)

## Configurações de Identidade

- Configurando seu **nome de usuário**

```shell
  $ git config --global user.name "seu-usuário"
```

- Configurando seu **email**

```shell
 $ git config --global user.email "seu-email"
```

## Configurações de Ambiente de Trabalho

- Configurando seu **editor de texto**

```shell
  $ git config --global core.editor <comando-do-editor>
```

> Nessa configuração o comando do editor varia dependendo do editor padrão a ser utilizado. Alguns editores e seus comandos: code (vscode), subl (sublime text), vim (vim).

> Caso seu sistema operacional seja *Windows*, se quiser alterar o editor padrão você deve passar, entre aspas, o caminho completo do executável do editor desejado no lugar do comando.

- Configurando o **nome padrão da branch** na criação do repositório

```shell
  $ git config --global init.defaultBranch <nome-da-branch>
```

> Essa opção não é obrigatória, é mais uma questão de comodidade para o usuário.

## Conferindo suas configurações

```shell
  $ git config --list
```

---

<div align="center">
<<< [[Instalação do Git]] | [[Protocolos e Transferência de Dados]] >>>
</div>