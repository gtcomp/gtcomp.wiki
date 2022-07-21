O uso de sistemas distribuídos para alocação de dados exige que transferências desses dados sejam feitas constantemente entre repositórios remotos e locais. Para que essas transferências sejam feitas alguns protocolos foram criados e estão disponíveis ao usuário para escolha. Esses protocolos efetuam essa comunicação de maneira organizada e segura, de acordo com um conjunto de regras particular de cada um deles. Entre eles, destacam-se: o **SSH** e o **HTTPS**.

## SSH ou HTTPS?

Os detalhes e divergências sobre o funcionamento de cada um desses protocolos são extensos e demandariam um estudo mais aprofundado para serem corretamente explicados. Muito mais do que essas linhas deste pequeno tutorial podem abordar. Portanto, por hora, contente-se com uma síntese bem resumida feita abaixo, voltada para o uso estritamente do Git e Github neste contexto do repositório do GTCOMP.

Quando trata-se de segurança e praticidade a resposta mais adequada sobre qual protocolo utilizar no contexto em que estamos é, com certeza, o **SSH**. Apesar de ser um pouco mais trabalhoso de configurar, especialmente se é a primeira vez que esteja fazendo tal, a comodidade do uso no cotidiano é bem melhor.

Por outro lado, o HTTPS pode ser útil apenas quando não temos intenção de alterar ou adicionar arquivos no repositório, ou seja, quando carregaremos localmente o repositório para leitura apenas. Isso se deve ao fato do HTTPS sempre exigir uma autenticação com usuário e senha do Github, o que não é algo prático.

[Mais informações sobre SSH - Github Docs](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/about-ssh)

[4.1 Git on the Server - The Protocols](https://git-scm.com/book/en/v2/Git-on-the-Server-The-Protocols)

> O último link é uma documentação oficial do Git e fala um pouco mais sobre as diferenças entre protocolos.

---

<div align="center">
<<< [[Configuração Inicial]] | [[Configurando o SSH]] >>>
</div>