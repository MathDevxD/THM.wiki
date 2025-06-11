Olá, hoje vamos resolver o ctf do pickle rick.

Ferramentas utilizadas:
Nmap
Burp
Nikto

Primeiro vamos scanear o ip do host 10.10.229.179 (nmap -sV -v -A <url>)

Vamos obter o seguinte resultado:

![image](https://github.com/user-attachments/assets/7d161f93-e238-4643-b432-edf126ce3cee)

### ## # 80/tcp open  http    Apache httpd 2.4.41 ((Ubuntu)

podemos observar que o host possui o serviço http rodando, então, agora, vamos dar uma olhada na página http.
 
![image](https://github.com/user-attachments/assets/8d59f4e6-f0f6-4793-adc8-d1714d429ed7)

Para continuar nossa analise vamos inspecionar a página em busca de alguma informação.

![image](https://github.com/user-attachments/assets/7323a815-5dfa-4b43-883a-b4211489b603)

agora temos o nome de usuário: R1ckRul3s

para o proximo passo vamos usar o dirb para achar diretórios na pagina (dirb <url>)

![image](https://github.com/user-attachments/assets/7ed4893b-71b1-4a9c-a9bc-aed8e566d013)

analisando o diretório robots.txt temos: Wubbalubbadubdub

agora iremos utilizar o nikto para analisar alguma vulnerabilidade.

![image](https://github.com/user-attachments/assets/8bd2a205-4eab-49ec-816b-ea1d03175d57)

descobrimos um diretório chamado "login.php"

vamos colocar os dados que encontramos 
![image](https://github.com/user-attachments/assets/2fd2e8dd-642e-4bc2-ae22-8e216004cc26)

conseguimos acesso ao painel de comandos 
![image](https://github.com/user-attachments/assets/76d6a3bc-5279-4369-8b4a-32e6fd6ef3bc)
dando o comando "ls" podemos ver que temos um arquivo chamado "Sup3rS3cretPickl3Ingred.txt", porem não conseguimos usar o comando cat para ler, entretando se usarmos o less conseguimos ler normalmente
less Sup3rS3cretPickl3Ingred.txt



![image](https://github.com/user-attachments/assets/151732cd-7551-46e2-a192-cac7b7d4e64c)

com o ls ../../../ para "navegarmos" pelos diretórios
ls ../../../home/rick/, podemos ver o arquivo "second ingredients"
less /home/rick/second\ ingredients, iremos conseguir o segundo ingrediente 
sudo ls /root -al
sudo less /root/3rd.txt
e assim finalizamos o ctf pickle rick


 