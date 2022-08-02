Para contribuir com o repositório através de algum conteúdo siga os passos seguintes.

# _Forks_

## O que são _forks_?

Um _fork_ é uma maneira disponível no Github para que desenvolvedores consigam fazer alterações num repositório que não lhes pertence de maneira local e remota através do seu próprio perfil na plataforma.

Ele difere do procedimento do `git clone` na medida que, se você faz um _fork_ de um repositório de terceiros poderá enviar suas alterações locais para um repositório remoto, que agora está localizado no seu perfil do Github e não no perfil do dono original.

## Como fazer um _fork_?

Para fazer um _fork_ clique no botão _fork_ nas opções do repositório exibidas no canto superior direito.

![forking](assets/forking.png)

Em seguida, você será redirecionado para uma tela parecida caso não tenha feito nenhum _fork_ anterior do mesmo projeto:

![fork-options](assets/fork-options.png)

## O que fazer depois do _fork_?

Agora que você já tem uma cópia do repositório vinculada a sua conta você pode começar a trabalhar nas alterações. Para isso, clone o repositório localmente, assim como feito em [[Apenas acessar o material]].

## Já tenho o repositório com o _fork_

Caso você já tenha o repositório vinculado à sua conta não há necessidade de fazer o fork novamente, basta puxar todas as possíveis atualizações do repositório oficial, seguindo as etapas:

1. Utilizando a URL de acesso do repositório, obtida no botão _Code_ (mesmo botão quando você vai usar o `git clone`), copie o link de acesso, seja por SSH ou HTTPS.
2. No terminal faça o seguinte:
   ```shell
   $ git remote add upstream <URL-do-repo>
   ```
   > Você pode utilizar outro nome no lugar de _upstream_, mas por convenção não troque.
3. Agora você precisa buscar os arquivos atualizados para fazer a junção da _branch_ remota do repositório oficial com a sua _branch_ local, para isso execute:
   ```shell
   $ git fetch upstream
   ```
4. Pronto, você já pode juntar as _branches_ da seguinte maneira:
   ```shell
   $ git merge upstream/main
   ```
5. Seu repositório local já está atualizado, para enviar essas atualizações para o repositório remoto vinculado a sua conta utilize o `git push`.

# Onde e Como devo trabalhar?

Alterações em projetos não costumam serem feitas direto na _branch_ principal, ou seja, a _main_. Normalmente, cria-se uma outra _branch_ ao lado e faz-se todas as alterações necessárias nessa nova _branch_. Recomendamos que siga sempre este procedimento.

## Criando uma _branch_ de trabalho

Utilize a seguinte estrutura para criar uma _branch_ em paralelo com a _main_:

```shell
   $ git checkout -b <nome-da-branch>
```

> Para o nome da _branch_, recomendamos que siga sempre o seguinte padrão: `feat/<nome-da-alteração>`.

## Fluxo de trabalho

Agora você pode fazer as alterações desejadas e/ou adicionar um conteúdo novo (seja este um código, uma apresentação em _Markdown_ entre outros).

### **Importante**

Caso for adicionar algo novo lembre-se de criar uma pasta no diretório raiz contendo o nome do conteúdo previamente.

Com tudo pronto, faça suas alterações e salve-as na história com um `git commit`.

## Enviando as alterações para o repositório remoto

Feitas todas as alterações, agora é hora de colocá-las disponíveis no repositório remoto original para que possam ser avaliadas e integradas ao conteúdo.

1. Utilize o seguinte comando:
   ```shell
   $ git push origin <nome-da-branch-de-trabalho>
   ```
2. Volte no Github na página do seu repositório vinculado a sua conta e abra um _Pull request_ clicando no botão que apareceu junto a um aviso na tela principal.
   ![pull-request](assets/pull-request.png)
3. Você vai ser levado a uma página onde poderá colocar uma mensagem curta descrevendo suas alterações (indicado pela seta) e um comentário se necessário. Após isso, confira no canto superior esquerdo se a opção _base repository_ está selecionado como **_gtcomp/gtcomp_**. Se sim, basta clicar no botão _Create pull request_.
   ![pull-request-edit](assets/pull-request-edit.png)
4. Pronto suas alterações já foram enviadas e agora estão em análise.
   ![pull-request-show](assets/pull-request-show.png)

---

<div align="center">
<<< [[Apenas acessar o material]] | [[Comunidade e Discussões]] >>>
</div>
