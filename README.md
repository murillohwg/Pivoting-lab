-----------------------------------------------------------------------------------------

Este laboratório simula um pivoting usando uma VM - Kali Linux. 
O objetivo é acessar um host interno usando um túnel SSH.

-----------------------------------------------------------------------------------------

#1. Crie o servidor HTTP local (com a porta que quiser):
mkdir ~/web_test
echo "Hello Pivot!" > ~/web_test/index.html
python3 -m http.server PORTA_INTERNA --directory ~/web_test

-----------------------------------------------------------------------------------------

#2. Crie um túnel SSH (porta local -> porta interna):
ssh -L PORTA_LOCAL:SEU_IP:PORTA_INTERNA  USER@SEU_IP

-----------------------------------------------------------------------------------------

#3. Teste o acesso pelo túnel SSH:
curl http://localhost:PORTA_LOCAL

*Saída esperada -> Hello Pivot!

-----------------------------------------------------------------------------------------
