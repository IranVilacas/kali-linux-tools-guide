# 02 — Análise de rede

Analisar tráfego é uma habilidade central de defesa: diagnosticar problemas, confirmar se a criptografia está funcionando e investigar incidentes. A regra é simples: **capture apenas tráfego da sua rede/laboratório ou com autorização**. Interceptar comunicação de terceiros é crime.

## Wireshark

- **O que é:** analisador de protocolos gráfico, padrão de mercado para estudo e troubleshooting de rede.
- **Para que serve:** ver pacotes, seguir conversas TCP, entender DNS/HTTP/TLS, medir latência e retransmissões, abrir arquivos `.pcap` de treino.
- **Quando usar (laboratório/defesa):** entre suas VMs, gere uma requisição HTTP para um servidor de treino e observe a diferença para HTTPS (conteúdo legível × cifrado). É a melhor forma de entender por que HTTPS importa.
- **Dificuldade:** iniciante (interface e filtros básicos) a avançado (dissectores, análise estatística).
- **Documentação oficial:** <https://www.wireshark.org/docs/>
- **Recurso de estudo:** *Wireshark User's Guide*: <https://www.wireshark.org/docs/wsug_html/> e os vídeos oficiais em [recursos/videos.md](../recursos/videos.md).

## tcpdump

- **O que é:** capturador de pacotes de linha de comando, presente em praticamente todo Linux.
- **Para que serve:** capturar tráfego em servidores sem interface gráfica e salvar em `.pcap` para analisar depois no Wireshark; checagens rápidas em laboratório.
- **Quando usar:** na VM de laboratório, capturar apenas o tráfego da interface do laboratório por poucos segundos e abrir o arquivo no Wireshark.
- **Dificuldade:** iniciante/intermediário (filtros BPF exigem prática).
- **Comandos básicos e seguros:**
  - `tcpdump --version` — versão instalada.
  - `man tcpdump` — manual local.
- **Documentação oficial (man page):** <https://www.tcpdump.org/manpages/tcpdump.1.html>

## Netdiscover (somente laboratório)

- **O que é:** ferramenta de descoberta de hosts em rede local usando ARP.
- **Para que serve:** inventário rápido de dispositivos em um segmento local — por exemplo, confirmar quais VMs estão ativas na rede host-only do laboratório.
- **Quando usar:** apenas na rede isolada do laboratório ou em rede própria com autorização. Em redes de terceiros, descoberta ativa gera tráfego e alertas.
- **Dificuldade:** iniciante.
- **Documentação oficial (repositório do projeto):** <https://github.com/netdiscover-scanner/netdiscover>

## Ettercap (apenas conceito e defesa)

- **O que é:** suíte clássica associada a ataques *man-in-the-middle* (MITM) em redes locais, ou seja, posicionar-se entre duas máquinas para observar/alterar o tráfego.
- **Por que estudar o conceito:** entender MITM explica a importância de HTTPS/TLS, validação de certificados, HSTS, segmentação de rede e proteções contra ARP spoofing (como Dynamic ARP Inspection em switches gerenciáveis).
- **O que este guia não faz:** não traz passo a passo de interceptação. Se um dia for estudar a ferramenta na prática, que seja em laboratório isolado, com suas próprias VMs, e com foco em **detectar e prevenir**.
- **Dificuldade:** intermediário/avançado.
- **Documentação oficial (repositório do projeto):** <https://github.com/Ettercap/ettercap>
- **Página no Kali:** <https://www.kali.org/tools/ettercap/>

## Defesa correspondente

- HTTPS em tudo, com certificados válidos e HSTS; nunca ignore alertas de certificado.
- Segmentação de rede (VLANs), isolamento de clientes em Wi-Fi de visitantes.
- Monitoramento de ARP e de tráfego anômalo; switches com proteções de camada 2 quando aplicável.
- Capturas de tráfego contêm dados sensíveis: guarde com acesso restrito e apague quando não forem mais necessárias (o `.gitignore` deste repositório já bloqueia `*.pcap`).
