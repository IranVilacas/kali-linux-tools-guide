# 01 — Reconhecimento

Reconhecimento é a etapa de **entender o ambiente antes de qualquer teste**: quais máquinas existem, quais serviços estão expostos e o que já é público sobre um domínio. Em defesa, é a mesma habilidade usada para inventário de ativos e redução de superfície de ataque.

> ⚠️ Só faça reconhecimento ativo (varreduras) em redes suas ou com autorização por escrito. Mesmo uma varredura "inofensiva" em rede de terceiros pode ser detectada, gerar alertas e ter consequências legais.

## Nmap

- **O que é:** scanner de rede e portas, o clássico inventário de hosts e serviços.
- **Para que serve:** descobrir quais máquinas estão ativas na sua rede de laboratório, quais portas estão abertas e qual serviço/versão responde em cada uma. Em defesa, serve para conferir se você não expôs serviços sem querer.
- **Quando usar (laboratório/defesa):** ao montar o laboratório, para confirmar que só as VMs esperadas aparecem; depois de configurar um servidor de treino, para validar o que ficou exposto.
- **Dificuldade:** iniciante (básico) a intermediário (scripts NSE, ajustes finos).
- **Comandos básicos e seguros:**
  - `nmap --version` — conferir a versão instalada.
  - `nmap -h` — ajuda resumida.
  - Varredura apenas na rede isolada do seu laboratório, por exemplo na faixa das suas VMs host-only, para inventário.
- **Documentação oficial:** <https://nmap.org/docs.html>
- **Recurso de estudo:** o livro oficial *Nmap Network Scanning*, gratuito online: <https://nmap.org/book/toc.html> (página de referência/man: <https://nmap.org/book/man.html>).

## Wireshark e tcpdump (visão geral)

- **O que são:** analisadores de pacotes. O Wireshark é gráfico; o tcpdump é de linha de comando. Ambos leem o tráfego que passa por uma interface ou por um arquivo de captura (`.pcap`).
- **Para que serve:** entender protocolos na prática (DNS, HTTP, TCP), diagnosticar problemas de rede e investigar tráfego suspeito **na sua rede**.
- **Quando usar:** gerar tráfego entre suas VMs e observar a conversa; abrir capturas de treino para estudar protocolos.
- **Dificuldade:** iniciante para o básico; intermediário/avançado para filtros e análise profunda.
- **Detalhes e links:** ver [02 — Análise de rede](02-analise-de-rede.md).

## theHarvester (OSINT público, com cautela)

- **O que é:** ferramenta de OSINT (inteligência de fontes abertas) que reúne informações **já públicas** sobre um domínio — por exemplo, subdomínios e registros em fontes como logs de transparência de certificados.
- **Para que serve (defesa):** uma organização pode usá-la para descobrir o que ela mesma expõe publicamente sem perceber (subdomínio esquecido, serviço antigo indexado) e corrigir.
- **Quando usar:** apenas sobre domínios **seus** ou com autorização. Coletar e-mails/nomes de pessoas de uma empresa terceira para montar ataques é exatamente o uso que este guia **não** ensina.
- **Cuidados:** respeite os termos de uso das fontes consultadas, limite o volume de consultas e trate qualquer dado coletado como sensível (não publique, não compartilhe).
- **Dificuldade:** iniciante/intermediário.
- **Documentação oficial (repositório do projeto):** <https://github.com/laramies/theHarvester>
- **Recurso de estudo:** o próprio README do projeto, que inclui orientações de uso responsável e escopo.

## Defesa correspondente

- Mantenha inventário de ativos e feche portas/serviços desnecessários.
- Monitore sua rede para varreduras incomuns (logs de firewall/IDS).
- Revise periodicamente o que sua organização expõe publicamente (DNS, certificados, subdomínios).
