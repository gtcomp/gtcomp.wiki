Explicadas as vantagens e motivos do uso do SSH, partiremos para como utilizá-lo.

[Connecting to GitHub with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)

> Documentação oficial do Github explicando todos os procedimentos abaixo.

## Conferindo se o sistema já conta com alguma chave SSH

1. Abra o Git Bash (_Windows_) ou o Terminal (_Linux_ / _macOS_).
2. Digite `ls -al ~/.ssh` para verificar se há algum arquivo `.ssh` no diretório.
3. Caso o comando retorne um erro alegando que o diretório não existe pule para a próxima seção: _Gerando uma nova chave SSH_.
4. Se existirem chaves já criadas cheque-as (caso queira utilizar alguma delas) se são do seguinte formato:

   - id_rsa.pub
   - id_ecdsa.pub
   - id_ed25519.pub

   Se sim, você pode utilizar alguma das chaves já criadas para fazer a integração com o Github, basta seguir a seção: _Adicionando uma chave ao ssh-agent_.

## Gerando uma nova chave SSH

1. Abra o Git Bash (_Windows_) ou o Terminal (_Linux_ / _macOS_).
2. Digite o seguinte comando:
   ```shell
    $ ssh-keygen -t ed25519 -C "seu-email"
   ```
   Caso seu sistema for _Legacy_ ao invés de _UEFI_, que não suporta o algoritmo Ed25519, utilize:
   ```shell
    $ ssh-keygen -t rsa -b 4096 -C "seu-email"
   ```
3. Se obtiver sucesso no comando a chave será criada e estará vinculada ao email fornecido.
4. Em seguida, será solicitada a confirmação do caminho padrão em que a chave será salva:

   ```shell
    # Windows
    > Enter a file in which to save the key (/c/Users/you/.ssh/id_algorithm):[Pressione Enter]

    # Linux
    > Enter a file in which to save the key (/home/you/.ssh/algorithm): [Pressione Enter]

    # macOS
    > Enter a file in which to save the key (/Users/you/.ssh/id_algorithm): [Pressione Enter]
   ```

   Confirme o caminho pressionando _Enter_

5. Confirmado o caminho de salvamento, o terminal irá pedir para você digitar uma frase de seguraça para utilizar a chave, caso não queira utilizar nenhuma frase pressione _Enter_.
   ```shell
    > Enter passphrase (empty for no passphrase): [Digite a frase]
    > Enter same passphrase again: [Digite a frase novamente]
   ```
   > Caso opte por utilizar a chave lembre-se de que sempre que fizer alguma alteração e for transferir para o repositório remoto terá que autenticar o acesso com a chave.

## Adicionando uma chave ao ssh-agent

1. Inicie o _ssh-agent_ em segundo plano a partir do seguinte comando:
   ```shell
    $ eval "$(ssh-agent -s)"
   ```
2. O retorno do processo deverá ser algo parecido com o seguinte:
   ```shell
    > Agent pid 59566
    # Este número é variável de acordo com o processo iniciado
   ```
3. Adicione a chave SSH ao agente seguindo o seguinte processo:

   ```shell
    # Windows / Linux
    $ ssh-add ~/.ssh/<nome-da-chave>
    # Geralmente o nome é id_ed25519
   ```

   > Para _macOS_ o processo desta etapa 3 é um pouco diferente e é melhor explicado pela documentação oficial em:
   > [Adicionando uma chave ao ssh-agent](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#adding-your-ssh-key-to-the-ssh-agent)

## Adicionando uma chave SSH ao Github

[Adicionando uma chave SSH ao Github - Github Docs](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)

1. Copie o conteúdo do arquivo `.pub` (`id_ed25519.pub` geralmente) da chave que deseja adicionar. A maneira de como copiar o conteúdo do arquivo fica a cargo do usuário.
   > O local do arquivo geralmente é o mesmo: `~/.ssh/id_ed25519.pub`
2. Feita a cópia vá até seu perfil do Github e clique em configurações.

   ![settings](https://user-images.githubusercontent.com/83987930/180056969-bfb65719-e157-4b42-be37-4dcdaf194be0.jpeg)

3. Em seguida, clique na opção _SSH and GPG Keys_ na seção de _Access_.

   ![ssh-gpg](https://user-images.githubusercontent.com/83987930/180058090-eb8df8ef-84e8-4359-9568-01f6b014df5a.jpeg)

4. Clique no botão para adicionar uma nova chave.

   ![new-key](https://user-images.githubusercontent.com/83987930/180058633-c3998abc-8101-4612-9eeb-6376a14f6b1f.jpeg)

5. Por fim, preencha os campos na caixa de texto corretamente e clique em adicionar chave.

   ![add-key](https://user-images.githubusercontent.com/83987930/180059071-92f20cff-d8f8-4512-a5bb-cca30987d4a6.jpeg)

6. Agora é só confirmar a adição digitando sua senha do Github, caso for pedido e tudo já está pronto para utilização.

---

<div align="center">
<<< [[Protocolos e Transferência de Dados]] | [[Primeiros Comandos]] >>>
</div>
