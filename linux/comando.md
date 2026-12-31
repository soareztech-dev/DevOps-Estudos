ls - lista a pasta
cd - entra na pasta
pwd - mostra onde estou
cp - copia
mv - move renomeia
rm - remove sem lixeira
ls -l - permissoes r ler w escrever x executar
chmod muda permissao: u dono g grupo o outros, r ler w escrever x executar, + adiciona - tira
ps aux lista processos, PID numero do processo, pipe entrega saida, grep filtra, kill PID encerra
df -h disco, free -h memoria RAM
ping testa se site responde, -c quantidade
systemctl status mostra servico, enabled inicia no boot
journalctl mostra logs, -n quantidade de linhas
find procura arquivo pelo nome, ponto pasta atual
variavel de ambiente guarda valor, cifrao pede o valor
apt instala programa, git guarda historico dos arquivos
id mostra usuario e grupos com numeros
/etc/passwd lista de usuarios, /etc/group lista de grupos
useradd cria usuario, userdel apaga
chown muda dono, chown dono:grupo muda os dois
chmod numero: r vale 4, w vale 2, x vale 1, soma por dono grupo outros
644 arquivo comum, 755 pasta/programa, 600 so o dono
ln -s cria atalho que quebra se apagar original, ln cria outro nome pro mesmo arquivo
tar -czf cria pacote, tar -tzf lista, tar -xzf extrai, -C pasta destino
