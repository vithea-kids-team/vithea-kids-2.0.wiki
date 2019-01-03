### Parte 0: Mudar a forma de obter as imagens

Uma vez que o fornecimento das imagens carregadas pelo cuidador funciona de forma diferente em development e em produção, é necessário seguir os seguintes passos antes de iniciar os scripts de deploy:

1. Entrar na pasta `server/conf`
2. No ficheiro `application.conf`, mudar o valor da flag `development` para `false`
3. Abrir a pasta `client`
4. Em todos os ficheiros de componente `.js` que tenham a flag `development`, mudar o seu valor para `false` (dica: usar uma IDE facilita a procura)

### Parte 1: Exportar a aplicação cliente (`deploy_script_1.sh`)

1. A partir da pasta raiz do VITHEA-Kids, fazer o build da aplicação:

> `cd client`

> `ng build --e=prod --t=production`

2. O comando anterior resultou numa nova pasta `dist`. É necessário renomear alguns ficheiros que lá se encontram, uma vez que são gerados com nomes diferentes cada vez que se faz um build (e estes têm de bater certo com as configurações):

> `cd dist`

> `find . -type f -name "inline*.bundle.js" -print0 | xargs -0 -I {} mv {} inline.bundle.js`

> `find . -type f -name "main*.bundle.js" -print0 | xargs -0 -I {} mv {} main.bundle.js`

> `find . -type f -name "scripts*.bundle.js" -print0 | xargs -0 -I {} mv {} scripts.bundle.js`

> `find . -type f -name "vendor*.bundle.js" -print0 | xargs -0 -I {} mv {} vendor.bundle.js`

> `find . -type f -name "styles*.bundle.css" -print0 | xargs -0 -I {} mv {} styles.bundle.css`

3. Voltar à pasta raiz, entrar no `server` e apagar de lá o build anterior do cliente:

> `cd server/public`

> `rm -rf *`

4. Voltar à pasta raiz e copiar o conteúdo da pasta `dist` para `server/public/`:

> `cp -r client/dist/* server/public/`

5. Entrar em `server/public/vithea-kids/assets` e mover o conteúdo dessa pasta (pastas `images` - apenas o logótipo e favicon - e `i18n`) para `server/public/`

### Parte 2: Exportar o pacote completo (`deploy_script_2.sh`)

1. Entrar na pasta `server` e correr:

> `sbt dist`

2. O comando anterior gera um zip com o nome `vithea-kids-2.0`, cujo conteúdo deve ser extraído para dentro de `target/universal/` depois de remover a versão anterior que lá se encontrava:

> `cd target/universal/`

> `rm -rf vithea-kids-2.0`

> `unzip vithea-kids-2.0.zip -d .`

3. Dentro da pasta extraída no passo anterior, aceder ao ficheiro `conf/application.conf` e mudar o nome da base de dados para `vithea_KIDS_2`

### Parte 3: Colocar a aplicação a correr na máquina virtual (`deploy_script_3.sh`)

1. Copiar a pasta `vithea-kids-2.0` para a sua área do L2F usando software para o efeito (e.g., WinSCP, CyberDuck) ou o seguinte comando:

>  `scp -r vithea-kids-2.0 [user]@ssh.l2f.inesc-id.pt:.` (em que `[user]` é o seu nome de utilizador no L2F)

2. Aceder à sua área no L2F por ssh:

> `ssh -XC [user]@ssh.l2f.inesc-id.pt`

3. Copiar a pasta `vithea-kids-2.0` para a máquina virtual do VITHEA-Kids:

> `scp -r vithea-kids-2.0 root@vithea-kids:.`

(para obter a password da máquina virtual, contactar @vania-mendonca - vania.mendonca@tecnico.ulisboa.pt)

4. Fazer backup da aplicação anterior e substituí-la pela nova:

> `mv vitheakids2 vitheakids2_backup_DDMMYYYY`

> `mv vithea-kids-2.0 vitheakids2`

5. Garantir que o Java 1.8 está no PATH do sistema operativo:

> `export JAVA_HOME=/opt/java/jdk1.8.0_121;export PATH=$JAVA_HOME/bin:cd$PATH;`

6. Verificar se há algum processo a correr na porta 9000:

> `lsof -i :9000`

Caso haja, terminar o processo em causa:

> `kill -9 [pid]` (em que `pid` é o id do processo)

Adicionalmente, entrar em `vitheakids2` e apagar o ficheiro `RUNNING PID`.

7. Entrar em `vitheakids2\bin` e dar permissões de execução ao executável `vithea-kids` 

> `cd vitheakids2\bin`

> `chmod +x vithea-kids`

8. Correr o comando `screen` para permitir que a aplicação fique a salvo de ser terminada passado algum tempo após o logout:

> `screen` (antes do logout, deve-se premir `Ctrl+A` seguido de `Ctrl+D`)

9. Correr a aplicação:

> `./vithea-kids -Dplay.crypto.secret=vitheakids &` (o `&` é necessário para a aplicação não terminar em resultado de outras serem corridas na consola)

*Notas:* 

* Caso haja algum warning relacionado com o "evolutions", correr antes com:

> `./vithea-kids -Dplay.crypto.secret=vitheakids -Dplay.evolutions.db.default.autoApply=true -Dplay.evolutions.db.default.autoApplyDowns=true &`

* Caso haja algum erro relacionado com impossibilidade de escrever em ficheiros temporários do mysql, é necessário reiniciar o mysql e fazer drop da base de dados:

> `etc/init.d/mysql restart`

> `mysql -u vitheakids_mng -p` 

(para obter a password da base de dados, contactar @vania-mendonca - vania.mendonca@tecnico.ulisboa.pt)

> > `drop database vithea_KIDS_2`

> > `create database vithea_KIDS_2`

> > `use vithea_KIDS_2`

Seguidamente, correr a aplicação usando o comando com mais opções mostrado acima.