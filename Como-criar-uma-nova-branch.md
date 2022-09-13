Para evitar erros ao subir o código local para o repositório, é recomendado criar uma branch e depois solicitar merge.

Como fazemos isso?

Pelo cmd, entre no caminho do seu diretório e execute os seguintes comandos:

-- git status
Esse comando mostra em qual branch você esta, provavelmente ira aparecer que você esta no ramo master.

-- git pull
Ao executar o git pull, você esta atualizando sua branch, ou seja, esta 'pegando' os novos códigos disponíveis no repositório.

-- git checkout -b NOME_DA_SUA_BRANCH
Este comando cria uma nova branch a partir da master. 

Com isso, você pode fazer todo o desenvolvimento necessário em sua branch e depois solicitar o merge para master. Assim, evitamos subir código errado ou algo do tipo.