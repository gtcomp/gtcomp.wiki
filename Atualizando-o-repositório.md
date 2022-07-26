Para fazer alterações e atualizar o repositório com algum conteúdo siga os seguintes passos.

## Trazendo o Repositório Remoto na Máquina Local

Primeiramente, é necessário trazer o repositório remoto atualizado para sua máquina em um repositório local. Para fazer isso você pode atualizar o seu repositório local do GTCOMP, caso já tenha transferido os dados anteriormente em algum lugar. Ou, caso não tenha transferido anteriormente, você deve cloná-lo em algum diretório.

### **Já tenho o repositório remoto na minha máquina**

Se este é o seu caso, utilize o comando `git pull` para trazer as atualizações do repositório remoto. **Atenção, você deve fazer isso sempre na branch _develop_, que é específica para desenvolvimento**.

### **Não tenho o repositório remoto na minha máquina**

Nesse caso, você utilizará a seguinte estrutura no terminal em um diretório que deseja puxar o repositório:

```shell
$ git clone <endereço-do-repo-remoto>
```

#### **Como obtenho o endereço do repositório remoto?**

É um processo bem simples, siga as etapas:

1. Vá até a página principal do repositório, aquela que aparece quando você entra pelo link do repositório.
2. Clique no botão verde escrito _Code_ e em seguida na opção SSH, caso esteja utilizando esta tecnologia.
   ![git-clone](https://user-images.githubusercontent.com/83987930/180088479-8e06a0ab-71de-44b7-be7b-69ceb1611f81.jpeg)
3. Copie o link evidenciado na caixa de texto clicando ao lado ou selecionando com o mouse.
4. Pronto, basta colar esse link no terminal como argumento do comando `git clone`.

## Onde e Como devo trabalhar?

Para uma melhor organização a branch _main_ do projeto está protegida de _commits_ indesejados, portanto para fazer alterações, utiliza-se a branch **_develop_** (cópia da _main_) como base.

Entretanto, as alterações a serem feitas no repositório remoto seguirão a seguinte hierarquia:

1. Garanta que você está na branch correta (_develop_) com o comando `git checkout develop`.
2. Partindo da branch _develop_, crie uma nova branch para trabalhar na alteração que você vai implementar ao repositório. Para isso utilize o comando `git checkout -b <nome-da-branch>`.
   > Nessa branch, recomendamos que siga sempre o seguinte padrão de nomenclatura: `feat-<nome-da-alteração>`.
3. Criada a sua branch de trabalho, faça as alterações propostas e lembre-se, para uma melhor organização, **sempre crie uma pasta com o novo conteúdo a ser adicionado**, ao invés de simplesmente postá-lo no diretório raiz. **Exceto quando a alteração for em conteúdos já presentes no repositório**.
4. Feitas as alterações, lembre-se de salvá-las como pontos na história através de _commits_ e você está pronto para enviar suas alterações para a branch _develop_.
5. Para fazer este envio siga as instruções:

   ```shell
    # Entre na branch develop
    $ git checkout develop

    # Traga atualizações de terceiros, se existirem
    $ git pull

    # Puxe as alterações da sua branch de trabalho para a branch develop
    $ git merge <nome-da-branch-de-trabalho>
   ```

6. Salve as alterações feitas na branch _develop_ por meio de um _commit_.
7. Salvas as alterações exclua a sua branch de trabalho da seguinte maneira:
   ```shell
    $ git branch -D <nome-da-branch>
   ```

## Enviando as alterações para a _main_

Suas alterações já foram feitas e estão contidas no ramo de desenvolvimento através da branch _develop_. Para solicitar o envio para a branch principal, _main_, siga as etapas:

1. Confira se não há atualizações de terceiros com o `git pull`.
2. Feito a verificação, empurre suas alterações para o repositório remoto através do comando `git push`.
3. Suas alterações já estão hospedadas no repositório remoto do Github, na branch _develop_.
4. Para enviar para a branch _main_ volte para a página principal do repositório, obtida pelo link. Normalmente um aviso de alterações recentes aparece logo na tela. Se este for o caso clique no botão verde _Compare & pull request_ do aviso.
   ![compare-pull-request](https://user-images.githubusercontent.com/83987930/180094103-3d18839a-b343-4a6b-a50f-4f11bbf0a31e.jpeg)
5. Caso o aviso não apareça clique no botão à esquerda que indica qual branch você está visualizando e selecione a branch _develop_.

   ![selecting-develop](https://user-images.githubusercontent.com/83987930/180093040-aa6b44dc-90a7-405f-882b-ebe4868d5bff.jpeg)

   Você agora está visualizando a branch _develop_, ignore a parte do aviso que diz quantos _commits_ você está atrás (_behind_) da _main_ e clique na parte do aviso que diz quantos _commits_ a branch está à frente (_ahead_) da _main_.

   ![commits-ahead-warning](https://user-images.githubusercontent.com/83987930/180095181-f6b77a50-0f25-4c7b-b62c-869585aadbdc.jpeg)

6. A página a seguir mostra em detalhes as alterações feitas pelos _commits_, clique no botão verde _Create pull request_.
   ![create-pull-request](https://user-images.githubusercontent.com/83987930/180095583-3930e1e9-d97c-4624-a685-dafb51e56375.jpeg)
7. Adicione um título e um comentário (se necessário) explicando suas alterações e clique em _Create Pull Request_.
   ![pull-request-info](https://user-images.githubusercontent.com/83987930/180096204-2964b6b6-1343-4f81-a284-6eeec902cacc.jpeg)
8. Pronto, suas alterações já foram encaminhadas e passarão por uma avaliação para finalmente integrarem a branch principal, basta aguardar.

> Vocẽ pode visualizar os _Pull requests_ ativos clicando na aba de _Pull requests_ no repositório.

![active-pull-requests](https://user-images.githubusercontent.com/83987930/180096766-51d72491-a084-497c-8e7e-e66d21b30652.jpeg)

## Atenção

1. **Nunca faça alterações na branch principal _main_**, suas alterações serão perdidas, pois, novamente, ela está protegida.
2. Ao longo das instruções houveram momentos em que solicitamos o comando `git pull`, **não negligencie essas solicitações**, se atualizações de terceiros já estiverem presentes na branch remota e ausentes na sua branch local haverá conflitos para enviar suas alterações, logo, é possível que você acabe perdendo elas.
3. Qualquer problema em alguma etapa dos processos apresentados, entre em contato com os administradores pela aba de _Discussões_ ou pelo grupo do _WhatsApp_ para uma resposta mais rápida.

---

<div align="center">
<<< [[Como Usar o Repositório]] | [[Comunidade e Discussões]] >>>
</div>
