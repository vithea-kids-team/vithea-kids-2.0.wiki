<ol>
<li> Na pasta client correr o comando:
<p>ng build --e=prod --t=production</p>
</li>
<li>Copiar o conteúdo da pasta client/dist (movendo o conteúdo da pasta vithea-kids/assets para a raiz) para a pasta server/public e atualizar o nome dos ficheiros em app/views/index.scala.html</li>
<li>Na pasta server correr o comando:
<p>sbt dist</p>
</li>
<li>É gerado um zip na pasta target/universal com as pastas bin, conf, lib, public, share - extrair tudo para uma pasta DEPLOY </li>
<li>Dentro da pasta conf/evolutions/default remover ficheiro 1.sql</li>
<li>Dentro da pasta conf, ficheiro application.conf alterar o nome da base de dados para vithea_KIDS_2</li>
<li>Aceder à maquina pessoal do l2f
<p>ssh -XC user@ssh.l2f.inesc-id.pt</p> </li>
<li>Enviar a pasta DEPLOY para essa máquina</li>
<li>A partir dessa máquina aceder à máquina do vithea-kids
<p>ssh -XC root@vithea-kids</p>
<p>pwd: LEL11vitL2F13</p></li>
<li><b>FAZER BACKUP DO CONTEÚDO DA PASTA VITHEAKIDS2 (que está na root)</b></li>
<li>Copiar o conteúdo da pasta DEPLOY para a pasta vitheakids2</li>
<li>Mudar a versão do Java para exercutar o vitheakids:
	<p>export JAVA_HOME=/opt/java/jdk1.8.0_121</p>
	<p>export PATH=$JAVA_HOME/bin:$PATH </p></li>
<li>Verificar se a porta está disponível:
<ul>
	<li>para ver se está a correr alguma processo na porta
		<p>lsof -i :9000</p></li>
	<li>se estiver 
		<p>kill -9 id_do_processo</p></li>
</ul></li>
<li>Na pasta vitheakids2/bin executar os comandos:
	<p>chmod +x vithea-kids (ou o nome do executável q está na pasta)</p>
	<p>./vithea-kids -Dplay.crypto.secret=vitheakids &</p>
        <p><b>Se der warning "Database needs evolutions!" correr: </b></p>
<p>./vithea-kids -Dplay.crypto.secret=vitheakids -Dplay.evolutions.db.default.autoApply=true -Dplay.evolutions.db.default.autoApplyDowns=true &</p>
</li>
Should be running fine by now.