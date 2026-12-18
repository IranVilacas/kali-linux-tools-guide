# Kali Linux Tools Guide — Guia de estudos de ferramentas de segurança

Guia educacional em português sobre as principais ferramentas do **Kali Linux** e suas utilidades, organizado por categoria, com links para documentação oficial, vídeos e documentos/PDFs de referência.

Este repositório é um **projeto de estudo e portfólio**: o objetivo é entender para que cada ferramenta serve, quando ela é usada em laboratório próprio ou em testes autorizados, e como esse conhecimento ajuda na defesa de sistemas. Não é um manual de invasão.

## ⚠️ Aviso ético e legal — leia antes de qualquer prática

- Use estas ferramentas **apenas** em sistemas e redes **seus** (laboratório próprio) ou com **autorização explícita e por escrito** do dono do sistema.
- Acessar, interceptar tráfego, testar senhas ou explorar vulnerabilidades em sistemas de terceiros sem autorização é ilegal no Brasil (por exemplo, a Lei nº 12.737/2012, conhecida como Lei Carolina Dieckmann, e o Marco Civil da Internet) e em praticamente todos os países.
- "É só um teste rápido" e "a rede estava aberta" **não** são autorização.
- Em plataformas de treino (TryHackMe, Hack The Box Academy, PortSwigger Web Security Academy etc.), pratique somente dentro dos laboratórios e regras da própria plataforma.
- Este guia evita de propósito instruções passo a passo para invadir sistemas, roubar credenciais, criar malware ou burlar proteções. Os comandos citados são básicos e defensivos/de laboratório (versão, ajuda, inventário da própria rede de laboratório).

## Como usar este guia

1. Monte primeiro um laboratório seguro (seção abaixo). Nunca pratique direto na sua rede doméstica de produção nem em redes de terceiros.
2. Siga a trilha de estudos para iniciante, uma categoria por vez.
3. Para cada ferramenta, leia a ficha (o que é, para que serve, quando usar, dificuldade), abra a documentação oficial e faça um exercício pequeno no laboratório.
4. Anote o que aprendeu e, principalmente, **qual defesa** corresponde a cada técnica. Quem entende o ataque defende melhor — e é isso que o mercado valoriza.
5. Use os arquivos em [`recursos/`](recursos/) para vídeos, PDFs/livros e laboratórios de prática.

## Índice por categorias

| # | Categoria | Ferramentas | Arquivo |
|---|-----------|-------------|---------|
| 1 | Reconhecimento | Nmap, Wireshark/tcpdump, theHarvester | [docs/01-reconhecimento.md](docs/01-reconhecimento.md) |
| 2 | Análise de rede | Wireshark, tcpdump, Netdiscover, Ettercap (conceito/defesa) | [docs/02-analise-de-rede.md](docs/02-analise-de-rede.md) |
| 3 | Testes web | ZAP, Burp Suite Community, Nikto, Gobuster | [docs/03-testes-web.md](docs/03-testes-web.md) |
| 4 | Senhas e autenticação | John the Ripper, Hashcat, Hydra (utilidade/defesa) | [docs/04-senhas-e-autenticacao.md](docs/04-senhas-e-autenticacao.md) |
| 5 | Forense e resposta a incidentes | Autopsy/The Sleuth Kit, Volatility 3, binwalk, strings, ExifTool | [docs/05-forense-e-resposta.md](docs/05-forense-e-resposta.md) |
| 6 | Engenharia reversa | Ghidra, Rizin/radare2, strings, file | [docs/06-engenharia-reversa.md](docs/06-engenharia-reversa.md) |
| 7 | Wireless | Aircrack-ng (conceito), defesa WPA2/WPA3 | [docs/07-wireless.md](docs/07-wireless.md) |
| 8 | Relatórios e defesa | Documentação de achados, CVSS, OWASP Top 10, hardening | [docs/08-relatorios-e-defesa.md](docs/08-relatorios-e-defesa.md) |

Referência rápida:

- ⌨️ [Referência de comandos](docs/referencia-de-comandos.md) — comandos Linux essenciais e opções principais das ferramentas, em tabelas com exemplos seguros de laboratório. É uma referência abrangente dos comandos mais usados; a lista completa de opções de cada ferramenta está em `--help`, `man` e na documentação oficial.

Recursos complementares:

- 🎬 [Vídeos e canais oficiais](recursos/videos.md)
- 📚 [PDFs, livros e documentos de referência](recursos/pdfs-e-livros.md)
- 🧪 [Laboratórios de prática](recursos/laboratorios.md)
- 🎤 [Como falar deste projeto em entrevista](GUIA-ENTREVISTA.md)

## Trilha de estudos para iniciante

Pensada para quem tem poucas horas por semana. Avance quando conseguir explicar o tema com suas palavras, não apenas repetir comandos.

1. **Fundamentos primeiro (1–2 semanas):** Linux básico (terminal, permissões, processos), redes (IP, portas, TCP/UDP, DNS, HTTP/HTTPS) e o laboratório seguro abaixo.
2. **Reconhecimento e rede:** Nmap e Wireshark/tcpdump no seu laboratório — inventarie suas VMs e observe o tráfego que você mesmo gerou.
3. **Web:** OWASP Top 10 + PortSwigger Web Security Academy; depois ZAP e Burp Suite Community contra aplicações de treino locais (Juice Shop, WebGoat, DVWA).
4. **Senhas e autenticação:** entenda hashing, salting, MFA e políticas de senha. John/Hashcat/Hydra entram como conceito e defesa, não como ataque a contas.
5. **Forense e resposta:** Autopsy, Volatility, ExifTool, strings e binwalk em arquivos/imagens de treino; leia o NIST SP 800-61 Rev. 3.
6. **Engenharia reversa (opcional, mais avançado):** file, strings, Ghidra e Rizin em binários de treino que você mesmo compilou.
7. **Wireless:** conceitos e defesa WPA2/WPA3 no seu próprio roteador de laboratório.
8. **Relatórios e defesa:** documente cada exercício como um achado profissional (impacto, evidência, recomendação) usando CVSS e OWASP como referência.

## Como montar um laboratório seguro

- **Máquina virtual isolada:** instale o Kali em uma VM (VirtualBox, VMware ou similar), nunca como sistema principal de uso diário. Baixe imagens apenas do site oficial: <https://www.kali.org/docs/tools/kali-tools/> (documentação de ferramentas) e da área de downloads do kali.org.
- **Rede host-only ou rede interna:** configure a rede das VMs de laboratório como *host-only*/*internal network*, sem acesso à internet e sem enxergar sua rede doméstica. Se precisar atualizar o Kali, conecte temporariamente, atualize e volte ao isolamento.
- **Snapshots:** tire um snapshot da VM limpa e restaure depois de cada exercício. Assim, qualquer erro some em segundos.
- **Alvos de treino locais:** rode aplicações intencionalmente vulneráveis (Juice Shop, WebGoat, DVWA) **somente** dentro do laboratório, acessíveis apenas pela rede isolada/localhost. Nunca exponha essas aplicações à internet.
- **Dados fictícios:** use contas, senhas e arquivos de teste criados por você. Nunca use credenciais reais em exercícios.
- **Registro:** mantenha um caderno de laboratório (data, objetivo, o que fez, resultado, defesa correspondente). Isso vira material de portfólio e de entrevista.

## Referências principais

- Documentação oficial do Kali Linux — ferramentas: <https://www.kali.org/docs/tools/kali-tools/>
- Metapacotes do Kali (conjuntos de ferramentas por área): <https://www.kali.org/docs/general-use/metapackages/>
- OWASP Top 10 (edição 2025): <https://top10.owasp.org/2025/>
- OWASP Web Security Testing Guide (WSTG): <https://wstg.owasp.org/>
- OWASP Cheat Sheet Series: <https://cheatsheetseries.owasp.org>
- NIST SP 800-61 Rev. 3 — resposta a incidentes (PDF oficial): <https://nvlpubs.nist.gov/nistpubs/specialpublications/NIST.SP.800-61r3.pdf>
- CVSS v4.0 — especificação oficial (FIRST): <https://www.first.org/cvss/specification-document>

## Sobre este projeto

Projeto de estudos de **Iran Vilacas**, formado em Sistemas de Informação, para organizar o aprendizado em segurança da informação com foco em defesa, laboratório próprio e testes autorizados. Os links foram verificados em dezembro de 2026 a partir das fontes oficiais de cada projeto; versões e páginas podem mudar — sempre confira a documentação oficial antes de usar qualquer ferramenta.

---
<!-- marca-iran-vilacas -->
### ✦ Marca do autor

<p align="center"><img src="https://raw.githubusercontent.com/IranVilacas/IranVilacas/main/assets/marca-iran.jpg" alt="Marca de Iran Vilacas" width="420"></p>

**Iran Vilacas** — Analista de Desenvolvimento Jr. | Sistemas de Informação  
[GitHub](https://github.com/IranVilacas) · [LinkedIn](https://www.linkedin.com/in/iran-vilacas-0ba99320a/) · Rio das Ostras/RJ, Brasil

> Construído com curiosidade, código e persistência. — **Iran Vilacas**
