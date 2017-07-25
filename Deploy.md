1. Na pasta client correr o comando:
	ng build --e=prod --t=production
2. Copiar o conteúdo da pasta client/dist para a pasta server/app/public e atualizar o nome dos ficheiros em app/views/index.scala.html
3. Na pasta server correr o comando:
	sbt dist
4. É gerado um zip na pasta target/universal com as pastas bin, conf, lib, outra - extrair tudo para uma pasta DEPLOY
5. Dentro da pasta conf/evolutions/default remover ficheiro 1.sql
6. Dentro da pasta conf, ficheiro application.conf alterar o nome da base de dados para vithea_KIDS_2

7. Aceder à maquina pessoal do l2f 
	ssh -XC user@ssh.l2f.inesc-id.pt
8. Enviar a pasta DEPLOY para essa máquina
9. A partir dessa máquina aceder à máquina do vithea-kids
	ssh -XC root@vithea-kids
	pwd: LEL11vitL2F13
10. FAZER BACKUP DO CONTEÚDO DA PASTA VITHEAKIDS2 (que está na root)
11. Copiar o conteúdo da pasta DEPLOY para a pasta vitheakids2
12. Mudar a versão do Java para exercutar o vitheakids:
	export JAVA_HOME=/opt/java/jdk_1.8.0_121 (verificar no histórico dos comandos)
	export PATH=$JAVA_HOME/bin:$PATH
13. Verificar se a porta está disponível:
	- para ver se está a correr alguma processo na porta
		lsof -i :9000
	- se estiver 
		kill -9 id_do_processo
14. Na pasta vitheakids2/bin executar os comandos:
	chmod +x vithea-kids (ou o nome do executável q está na pasta)
	./vithea-kids -Dplay.crypto.secret=vitheakids

Should be running fine by now.