# Referência rápida de comandos

Referência **abrangente dos comandos essenciais e mais usados** — Linux do dia a dia e as opções principais das ferramentas deste guia — com sintaxe, função e exemplo seguro em laboratório autorizado.

> ⚠️ **Importante sobre "todos os comandos":** nenhuma lista cabe em um arquivo. Cada ferramenta tem dezenas/centenas de opções que mudam a cada versão. A lista completa e atual está sempre em `--help`, `man <comando>` e na documentação oficial linkada em cada capítulo. Use esta referência para o essencial e consulte o manual para o resto.
>
> Regras de uso: pratique apenas no seu laboratório isolado ou com autorização por escrito. Exemplos com `192.168.56.x` pressupõem a rede host-only das suas VMs; `localhost` pressupõe aplicação de treino local. Sem payloads, sem exploração detalhada e sem quebra de credenciais reais.

## 1. Linux essencial

### Navegação e arquivos

| Comando | Função | Exemplo seguro |
|---|---|---|
| `pwd` | Mostrar diretório atual | `pwd` |
| `ls -la` | Listar arquivos, inclusive ocultos, com detalhes | `ls -la ~/laboratorio` |
| `cd <pasta>` | Entrar em uma pasta (`cd ..` volta, `cd ~` vai para home) | `cd ~/laboratorio` |
| `mkdir -p <pasta>` | Criar pasta (e pais, se preciso) | `mkdir -p ~/laboratorio/capturas` |
| `touch <arquivo>` | Criar arquivo vazio / atualizar data | `touch notas.md` |
| `cp -r <origem> <destino>` | Copiar arquivo/pasta | `cp -r projeto projeto-backup` |
| `mv <origem> <destino>` | Mover/renomear | `mv notas.md notas-lab.md` |
| `rm <arquivo>` | Apagar arquivo (sem lixeira; confira antes) | `rm arquivo-temporario.txt` |
| `cat <arquivo>` | Mostrar conteúdo | `cat notas.md` |
| `less <arquivo>` | Ler paginado (`q` sai, `/texto` busca) | `less /var/log/syslog` |
| `head -n 20 <arquivo>` / `tail -n 20 <arquivo>` | Primeiras/últimas linhas | `tail -n 50 app.log` |
| `tail -f <arquivo>` | Acompanhar log em tempo real | `tail -f app.log` |
| `find <pasta> -name "<padrão>"` | Buscar arquivos por nome | `find ~ -name "*.pcap"` |
| `grep -i "<texto>" <arquivo>` | Buscar texto (sem diferenciar maiúsculas) | `grep -i "erro" app.log` |
| `grep -r "<texto>" <pasta>` | Buscar texto recursivamente | `grep -r "TODO" ~/projeto` |
| `wc -l <arquivo>` | Contar linhas | `wc -l app.log` |
| `diff <a> <b>` | Comparar dois arquivos | `diff config-antiga.txt config-nova.txt` |
| `tar -czf <saida.tar.gz> <pasta>` | Compactar pasta | `tar -czf backup-lab.tar.gz ~/laboratorio` |
| `tar -xzf <arquivo.tar.gz>` | Descompactar | `tar -xzf backup-lab.tar.gz` |
| `zip -r <saida.zip> <pasta>` / `unzip <arquivo.zip>` | Compactar/descompactar ZIP | `unzip material.zip` |

### Permissões e usuários

| Comando | Função | Exemplo seguro |
|---|---|---|
| `whoami` / `id` | Usuário atual e seus grupos | `id` |
| `chmod <modo> <arquivo>` | Alterar permissões (ex.: `chmod 600` = só dono lê/escreve) | `chmod 600 chave-de-treino.pem` |
| `chown <usuario>:<grupo> <arquivo>` | Alterar dono/grupo | `sudo chown kali:kali notas.md` |
| `sudo <comando>` | Executar como administrador (use só quando necessário) | `sudo apt update` |
| `passwd` | Trocar sua senha | `passwd` |
| `ls -l` (coluna de permissões) | Conferir quem pode ler/escrever/executar | `ls -l ~/laboratorio` |

### Sistema e processos

| Comando | Função | Exemplo seguro |
|---|---|---|
| `uname -a` | Informações do sistema/kernel | `uname -a` |
| `hostnamectl` | Nome e dados da máquina | `hostnamectl` |
| `uptime` | Tempo ligado e carga | `uptime` |
| `df -h` | Espaço em disco | `df -h` |
| `du -sh <pasta>` | Tamanho de uma pasta | `du -sh ~/laboratorio` |
| `free -h` | Memória RAM/swap | `free -h` |
| `ps aux` | Processos em execução | `ps aux \| grep wireshark` |
| `top` / `htop` | Monitor de processos em tempo real | `htop` |
| `kill <PID>` | Encerrar processo pelo PID | `kill 1234` |
| `systemctl status <serviço>` | Estado de um serviço | `systemctl status ssh` |
| `journalctl -xe` | Logs recentes do sistema | `journalctl -xe` |
| `dmesg \| tail` | Últimas mensagens do kernel | `dmesg \| tail -n 30` |
| `history` | Histórico de comandos | `history \| tail` |
| `man <comando>` | Manual completo | `man nmap` |
| `<comando> --help` | Ajuda resumida | `nmap --help` |
| `which <comando>` | Caminho do executável | `which python3` |

### Pacotes no Kali/Debian (APT)

| Comando | Função | Exemplo seguro |
|---|---|---|
| `sudo apt update` | Atualizar lista de pacotes | `sudo apt update` |
| `sudo apt full-upgrade` | Atualizar o sistema (Kali é rolling release) | `sudo apt full-upgrade` |
| `sudo apt install <pacote>` | Instalar pacote | `sudo apt install wireshark` |
| `sudo apt remove <pacote>` | Remover pacote | `sudo apt remove pacote-de-treino` |
| `apt search <termo>` | Buscar pacotes | `apt search netdiscover` |
| `apt show <pacote>` | Detalhes de um pacote | `apt show nmap` |
| `dpkg -l \| grep <termo>` | Ver pacotes instalados | `dpkg -l \| grep burp` |

### Rede (diagnóstico da sua máquina/laboratório)

| Comando | Função | Exemplo seguro |
|---|---|---|
| `ip a` | Interfaces e endereços IP | `ip a` |
| `ip route` | Tabela de rotas/gateway | `ip route` |
| `ping -c 4 <host>` | Testar conectividade (4 pacotes) | `ping -c 4 192.168.56.1` |
| `ss -tulpn` | Portas abertas e processos (na sua máquina) | `ss -tulpn` |
| `dig <dominio>` | Consulta DNS detalhada | `dig exemplo.local` |
| `nslookup <dominio>` | Consulta DNS simples | `nslookup exemplo.local` |
| `curl -I <url>` | Cabeçalhos HTTP de uma URL (sua/lab) | `curl -I http://localhost:3000` |
| `curl <url>` | Baixar/mostrar conteúdo | `curl http://localhost:3000` |
| `wget <url>` | Baixar arquivo | `wget http://localhost:3000/arquivo.txt` |
| `ssh <usuario>@<host>` | Acesso remoto seguro (suas máquinas) | `ssh kali@192.168.56.10` |
| `scp <arquivo> <usuario>@<host>:<pasta>` | Copiar arquivo via SSH | `scp notas.md kali@192.168.56.10:~/` |
| `hostname -I` | IPs da máquina | `hostname -I` |
| `cat /etc/resolv.conf` | Servidores DNS configurados | `cat /etc/resolv.conf` |
| `cat /etc/hosts` | Mapeamentos locais de nomes | `cat /etc/hosts` |

### Hashes e integridade (defesa/forense)

| Comando | Função | Exemplo seguro |
|---|---|---|
| `sha256sum <arquivo>` | Calcular hash SHA-256 | `sha256sum imagem-de-treino.img` |
| `sha256sum -c <arquivo.sha256>` | Conferir hashes de uma lista | `sha256sum -c hashes.txt` |
| `md5sum <arquivo>` | Hash MD5 (só integridade legada; não use para senhas) | `md5sum arquivo.txt` |
| `file <arquivo>` | Tipo real do arquivo | `file binario-de-treino` |
| `strings <arquivo> \| head` | Textos legíveis em binário de treino | `strings programa \| head -n 50` |
| `exiftool <arquivo>` | Metadados de foto/documento seu | `exiftool foto-de-treino.jpg` |

## 2. Nmap (inventário do laboratório)

Documentação completa: <https://nmap.org/docs.html> · `man nmap`

| Comando/opção | Função | Exemplo seguro (só laboratório) |
|---|---|---|
| `nmap --version` | Versão instalada | `nmap --version` |
| `nmap -h` | Ajuda resumida | `nmap -h` |
| `nmap <IP>` | Varredura padrão de um host seu | `nmap 192.168.56.10` |
| `nmap <rede>/24` | Inventário da rede host-only do lab | `nmap 192.168.56.0/24` |
| `nmap -sn <rede>/24` | Só descobrir hosts ativos (sem portas) | `nmap -sn 192.168.56.0/24` |
| `nmap -sV <IP>` | Detectar serviço/versão nas portas abertas | `nmap -sV 192.168.56.10` |
| `nmap -p 22,80,443 <IP>` | Testar portas específicas | `nmap -p 22,80,443 192.168.56.10` |
| `nmap -p- <IP>` | Todas as portas TCP (lento; só no lab) | `nmap -p- 192.168.56.10` |
| `nmap -O <IP>` | Estimar sistema operacional | `sudo nmap -O 192.168.56.10` |
| `nmap -A <IP>` | Agressivo: SO, versão, scripts padrão, traceroute | `nmap -A 192.168.56.10` |
| `nmap -sU <IP>` | Portas UDP (lento) | `sudo nmap -sU --top-ports 20 192.168.56.10` |
| `nmap --top-ports <n> <IP>` | Portas mais comuns | `nmap --top-ports 100 192.168.56.10` |
| `nmap -oN <arquivo> <IP>` | Salvar saída em texto | `nmap -oN inventario.txt 192.168.56.0/24` |
| `nmap -oX <arquivo.xml> <IP>` | Salvar em XML | `nmap -oX inventario.xml 192.168.56.10` |
| `nmap -iL <lista.txt>` | Alvos a partir de arquivo (seus hosts) | `nmap -iL hosts-do-lab.txt` |
| `nmap --script <nome> <IP>` | Script NSE específico (leia antes o que faz) | `nmap --script banner 192.168.56.10` |
| `nmap -T<0-5> <IP>` | Ritmo da varredura (menor = mais lento/discreto) | `nmap -T3 192.168.56.10` |
| `nmap -v <IP>` | Saída detalhada | `nmap -v 192.168.56.10` |
| `nmap --open <IP>` | Mostrar só portas abertas | `nmap --open 192.168.56.0/24` |

## 3. Wireshark / tshark / tcpdump (sua rede)

Documentação: <https://www.wireshark.org/docs/> · <https://www.tcpdump.org/manpages/tcpdump.1.html>

| Comando/opção | Função | Exemplo seguro |
|---|---|---|
| `wireshark &` | Abrir interface gráfica | `wireshark &` |
| `tshark -D` | Listar interfaces de captura | `tshark -D` |
| `tshark -i <iface> -c 20` | Capturar 20 pacotes da interface do lab | `sudo tshark -i eth1 -c 20` |
| `tshark -r <arquivo.pcap>` | Ler captura salva | `tshark -r captura-lab.pcap` |
| `tshark -r <arq> -Y "http"` | Filtrar exibição (ex.: só HTTP) | `tshark -r captura-lab.pcap -Y "http"` |
| `tcpdump --version` | Versão | `tcpdump --version` |
| `tcpdump -D` | Listar interfaces | `tcpdump -D` |
| `tcpdump -i <iface> -c 20` | Capturar 20 pacotes (interface do lab) | `sudo tcpdump -i eth1 -c 20` |
| `tcpdump -i <iface> -w <arq.pcap>` | Salvar captura para abrir no Wireshark | `sudo tcpdump -i eth1 -w captura-lab.pcap` |
| `tcpdump -r <arq.pcap>` | Ler captura salva | `tcpdump -r captura-lab.pcap` |
| `tcpdump -n` | Não resolver nomes (saída mais rápida) | `sudo tcpdump -i eth1 -n -c 20` |
| `tcpdump host <IP>` | Filtrar por host do lab | `sudo tcpdump -i eth1 host 192.168.56.10` |
| `tcpdump port 53` | Filtrar por porta (ex.: DNS) | `sudo tcpdump -i eth1 port 53 -c 20` |
| `tcpdump -A` | Mostrar conteúdo ASCII (só tráfego seu de treino) | `sudo tcpdump -i eth1 -A -c 5 port 80` |

Filtros de exibição úteis no Wireshark: `ip.addr == 192.168.56.10`, `tcp.port == 443`, `dns`, `http.request`, `tls.handshake.type == 1`.

## 4. theHarvester e Netdiscover (cautela)

| Comando/opção | Função | Exemplo seguro |
|---|---|---|
| `theHarvester -h` | Ajuda | `theHarvester -h` |
| `theHarvester -d <dominio-seu> -b crtsh` | OSINT público de domínio **seu** via logs de certificados | `theHarvester -d meu-dominio-de-treino.example -b crtsh` |
| `netdiscover -h` | Ajuda | `netdiscover -h` |
| `netdiscover -i <iface> -r <rede>/24` | Descoberta ARP só na rede do laboratório | `sudo netdiscover -i eth1 -r 192.168.56.0/24` |
| `netdiscover -p` | Modo passivo (só escuta) | `sudo netdiscover -i eth1 -p` |

## 5. Testes web (aplicação local de treino)

### ZAP e Burp Suite Community

São ferramentas gráficas; o essencial é o fluxo, não comandos:

| Ação | Função |
|---|---|
| Abrir o ZAP/Burp e definir **escopo** | Limitar testes apenas à aplicação local autorizada |
| Navegar pela aplicação de treino via proxy | Mapear páginas e requisições |
| Inspecionar requisição/resposta | Entender parâmetros, cookies e cabeçalhos |
| Repetir requisição alterando 1 valor (Repeater) | Testar comportamento do servidor de treino |
| Varredura ativa (ZAP) só no alvo local | Verificações automatizadas no laboratório |
| Exportar relatório | Base para o relatório do achado |

Comandos de apoio:

| Comando | Função | Exemplo seguro |
|---|---|---|
| `zaproxy -version` | Versão do ZAP (se disponível no PATH) | `zaproxy -version` |
| `burpsuite` | Abrir o Burp Suite no Kali | `burpsuite &` |

### Nikto (servidor local de treino)

Documentação: <https://github.com/sullo/nikto>

| Comando/opção | Função | Exemplo seguro |
|---|---|---|
| `nikto -Version` | Versão | `nikto -Version` |
| `nikto -Help` | Ajuda completa | `nikto -Help` |
| `nikto -h <host>` | Verificar servidor web local | `nikto -h http://localhost:3000` |
| `nikto -h <host> -p <porta>` | Porta específica | `nikto -h localhost -p 8080` |
| `nikto -h <host> -ssl` | Alvo HTTPS local | `nikto -h https://localhost:8443 -ssl` |
| `nikto -h <host> -o <arquivo>` | Salvar relatório | `nikto -h http://localhost:3000 -o nikto-lab.txt` |
| `nikto -h <host> -Format txt` | Formato do relatório | `nikto -h http://localhost:3000 -Format txt` |
| `nikto -list-plugins` | Listar plugins | `nikto -list-plugins` |
| `nikto -update` | Atualizar base de verificações | `nikto -update` |

### Gobuster (somente alvo autorizado/local)

Documentação: <https://github.com/OJ/gobuster>

| Comando/opção | Função | Exemplo seguro |
|---|---|---|
| `gobuster --help` | Ajuda | `gobuster --help` |
| `gobuster dir --help` | Ajuda do modo diretórios | `gobuster dir --help` |
| `gobuster dir -u <url-local> -w <wordlist>` | Enumerar caminhos na aplicação local de treino | `gobuster dir -u http://localhost:3000 -w /usr/share/wordlists/dirb/common.txt` |
| `-t <n>` | Threads (use pouco no lab) | `... -t 10` |
| `-x php,html,txt` | Extensões a testar | `... -x php,html,txt` |
| `-s 200,301,403` | Códigos HTTP de interesse | `... -s 200,301,403` |
| `-o <arquivo>` | Salvar saída | `... -o gobuster-lab.txt` |
| `--no-error` | Ocultar erros de conexão | `... --no-error` |

## 6. Senhas e autenticação (conceito/defesa)

Sem comandos de ataque a contas. O uso legítimo aqui é **auditoria autorizada de hashes seus/de laboratório** e estudo comparativo de algoritmos.

| Comando/opção | Função | Exemplo seguro |
|---|---|---|
| `john --help` | Ajuda do John the Ripper | `john --help` |
| `john --list=formats` | Formatos de hash suportados | `john --list=formats \| head` |
| `hashcat --help` | Ajuda do Hashcat | `hashcat --help` |
| `hashcat --version` | Versão | `hashcat --version` |
| `hashcat -I` | Informações de dispositivos (GPU/CPU) | `hashcat -I` |
| `hydra -h` | Ajuda do Hydra (conhecer a ameaça; defesa no cap. 04) | `hydra -h` |
| `openssl passwd -6` | Gerar hash de senha de treino (SHA-512 crypt) para estudo | `openssl passwd -6` |
| `htpasswd -nbB usuario 'senha-de-treino'` | Gerar hash bcrypt de treino (pacote apache2-utils) | `htpasswd -nbB aluno 'senha-de-treino'` |

Exercício defensivo sugerido: gere hashes de treino com algoritmos diferentes, compare o custo de verificação e documente por que Argon2/bcrypt são recomendados para armazenar senhas.

## 7. Forense e resposta (arquivos/imagens de treino)

| Comando/opção | Função | Exemplo seguro |
|---|---|---|
| `autopsy` | Abrir o Autopsy (interface gráfica) | `autopsy &` |
| `fls -r <imagem>` | Listar arquivos de uma imagem de disco de treino (TSK) | `fls -r imagem-treino.img` |
| `icat <imagem> <inode>` | Extrair conteúdo por inode (cópia de treino) | `icat imagem-treino.img 1234 > arquivo-recuperado.txt` |
| `mmls <imagem>` | Mostrar partições da imagem | `mmls imagem-treino.img` |
| `vol -h` / `volatility3 -h` | Ajuda do Volatility 3 (nome varia por instalação) | `vol -h` |
| `vol -f <memoria.raw> windows.pslist` | Listar processos de dump de memória de treino (Windows) | `vol -f memoria-treino.raw windows.pslist` |
| `vol -f <memoria.raw> linux.pslist` | Idem para dump Linux de treino | `vol -f memoria-treino.raw linux.pslist` |
| `binwalk <arquivo>` | Identificar conteúdo embutido em firmware/arquivo seu | `binwalk firmware-de-treino.bin` |
| `binwalk --help` | Ajuda | `binwalk --help` |
| `strings -n 8 <arquivo>` | Textos com pelo menos 8 caracteres | `strings -n 8 programa-de-treino \| head` |
| `strings -t x <arquivo>` | Textos com deslocamento (offset) em hexadecimal | `strings -t x programa-de-treino \| head` |
| `exiftool -ver` | Versão do ExifTool | `exiftool -ver` |
| `exiftool <arquivo>` | Ler metadados | `exiftool foto-de-treino.jpg` |
| `exiftool -a -u -g1 <arquivo>` | Todos os metadados, agrupados | `exiftool -a -u -g1 foto-de-treino.jpg` |
| `exiftool -gps:all <foto>` | Ver dados de GPS da sua foto | `exiftool -gps:all minha-foto.jpg` |
| `exiftool -all= <copia>` | Remover metadados de uma **cópia** sua antes de publicar | `cp foto.jpg foto-publicar.jpg && exiftool -all= foto-publicar.jpg` |
| `sha256sum <evidencia>` | Hash para cadeia de custódia | `sha256sum imagem-treino.img` |
| `dd if=<origem> of=<copia> bs=4M status=progress` | Copiar imagem (trabalhe sempre na cópia) | `dd if=disco-treino.img of=copia.img bs=4M status=progress` |

## 8. Engenharia reversa (binários de treino)

| Comando/opção | Função | Exemplo seguro |
|---|---|---|
| `file <binario>` | Tipo/arquitetura do binário | `file programa-de-treino` |
| `strings <binario> \| head` | Textos legíveis | `strings programa-de-treino \| head -n 50` |
| `readelf -h <binario>` | Cabeçalho ELF | `readelf -h programa-de-treino` |
| `readelf -S <binario>` | Seções do ELF | `readelf -S programa-de-treino` |
| `objdump -d <binario> \| head` | Disassembly (trecho) | `objdump -d programa-de-treino \| head -n 60` |
| `nm <binario>` | Símbolos (se não estiver stripped) | `nm programa-de-treino` |
| `ldd <binario>` | Bibliotecas dinâmicas ligadas | `ldd programa-de-treino` |
| `ghidraRun` | Abrir o Ghidra (nome pode variar; no Kali, menu de aplicativos) | `ghidraRun &` |
| `rizin -v` | Versão do Rizin | `rizin -v` |
| `rizin <binario>` | Abrir binário de treino no Rizin | `rizin programa-de-treino` |
| Dentro do Rizin: `aaa` | Análise automática | `aaa` |
| Dentro do Rizin: `afl` | Listar funções encontradas | `afl` |
| Dentro do Rizin: `pdf @ main` | Disassembly da função main | `pdf @ main` |
| Dentro do Rizin: `iz` | Strings do binário | `iz` |
| Dentro do Rizin: `q` | Sair | `q` |
| `r2 -v` | Versão do radare2 (se instalado) | `r2 -v` |

## 9. Wireless e Ettercap (apenas verificação/conceito)

Sem comandos de captura/quebra/interceptação. Para defesa, o essencial está no capítulo 07.

| Comando/opção | Função | Exemplo seguro |
|---|---|---|
| `aircrack-ng --help` | Ajuda da suíte | `aircrack-ng --help` |
| `iwconfig` | Interfaces wireless e modo atual | `iwconfig` |
| `nmcli device wifi list` | Redes Wi-Fi visíveis (diagnóstico) | `nmcli device wifi list` |
| `ettercap -h` | Ajuda (conceito/defesa no cap. 02) | `ettercap -h` |
| `ettercap --version` | Versão | `ettercap --version` |

## 10. Git essencial (para este repositório)

| Comando | Função | Exemplo seguro |
|---|---|---|
| `git status` | Estado do repositório | `git status` |
| `git add <arquivo>` | Preparar arquivo para commit | `git add README.md` |
| `git commit -m "<mensagem>"` | Registrar alterações | `git commit -m "Atualiza guia do Nmap"` |
| `git log --oneline` | Histórico resumido | `git log --oneline` |
| `git diff` | Ver alterações não commitadas | `git diff` |
| `git branch` | Listar branches | `git branch` |
| `git checkout -b <branch>` | Criar e trocar de branch | `git checkout -b estudos-web` |
| `git pull` / `git push` | Baixar/enviar alterações do remoto | `git pull` |
| `git clone <url>` | Clonar repositório | `git clone https://github.com/laramies/theHarvester` |

## Como descobrir o restante dos comandos

1. `<comando> --help` — ajuda rápida da versão instalada.
2. `man <comando>` — manual completo (busque com `/texto`, saia com `q`).
3. Documentação oficial linkada em cada capítulo deste guia.
4. No Kali, a página de cada ferramenta em <https://www.kali.org/docs/tools/kali-tools/> traz pacotes e exemplos de ajuda.

> Dica de estudo: para cada comando novo, anote no caderno de laboratório o que ele faz, em qual alvo autorizado você testou e qual é a defesa correspondente. Comando sem contexto não vira conhecimento.
