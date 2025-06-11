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

agora iremos o nikto para analisar alguma vulnerabilidade.



