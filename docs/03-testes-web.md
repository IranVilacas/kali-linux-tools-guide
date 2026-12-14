# 03 — Testes de segurança web

Testes web avaliam aplicações contra falhas como as do **OWASP Top 10** (controle de acesso quebrado, injeção, falhas de autenticação etc.). Pratique apenas em aplicações de treino locais (Juice Shop, WebGoat, DVWA) ou com autorização por escrito — scanners geram muitas requisições e podem derrubar ou degradar um site real.

Referências de método:

- OWASP Top 10 (2025): <https://top10.owasp.org/2025/>
- OWASP Web Security Testing Guide (WSTG): <https://wstg.owasp.org/>
- PortSwigger Web Security Academy (laboratórios guiados e gratuitos): <https://portswigger.net/web-security>

## ZAP (antes conhecido como OWASP ZAP)

- **O que é:** proxy e scanner de segurança para aplicações web, gratuito e de código aberto. Observação: desde agosto de 2023 o ZAP não é mais um projeto OWASP; o nome atual é apenas **ZAP** (ZAP by Checkmarx) — a própria página oficial explica: <https://www.zaproxy.org/docs/nowaspzap/>.
- **Para que serve:** interceptar e inspecionar requisições do seu navegador contra a aplicação de treino, mapear páginas (spider) e rodar verificações automatizadas **na aplicação local de laboratório**.
- **Quando usar:** depois de subir Juice Shop/WebGoat/DVWA no laboratório, para ver como um scanner enxerga a aplicação e comparar com os achados manuais.
- **Dificuldade:** iniciante/intermediário.
- **Documentação oficial:** <https://www.zaproxy.org/docs/>
- **Recurso de estudo:** *ZAP Getting Started Guide* (PDF oficial; atenção: é da versão 2.8, antiga — use como introdução e confira a documentação atual para detalhes): <https://www.zaproxy.org/pdf/ZAPGettingStartedGuide-2.8.pdf>

## Burp Suite Community Edition

- **O que é:** plataforma de testes web da PortSwigger; a edição Community é gratuita e focada em testes manuais (Proxy, Repeater, Decoder; Intruder com limitações).
- **Para que serve:** interceptar requisições da sua aplicação de treino, repetir e modificar uma requisição por vez para entender como o servidor responde, e estudar o fluxo HTTP em detalhe.
- **Quando usar:** junto com os laboratórios da Web Security Academy e com as aplicações locais de treino. Defina sempre o escopo (scope) apenas para o alvo autorizado.
- **Dificuldade:** iniciante/intermediário.
- **Documentação oficial (primeiros passos):** <https://portswigger.net/burp/documentation/desktop/getting-started>
- **Recurso de estudo:** Web Security Academy: <https://portswigger.net/web-security> e treinamentos da PortSwigger: <https://portswigger.net/training>

## Nikto

- **O que é:** scanner clássico de servidores web que verifica configurações perigosas, arquivos/páginas conhecidas e cabeçalhos ausentes.
- **Para que serve:** uma "segunda opinião" rápida sobre um servidor de treino: o que está exposto, quais cabeçalhos de segurança faltam, versões anunciadas.
- **Quando usar:** apenas contra servidor local de laboratório ou alvo autorizado. Scanners são ruidosos e aparecem em logs — isso é esperado e deve estar no escopo autorizado.
- **Dificuldade:** iniciante.
- **Comando básico e seguro:** `nikto -Version` (versão) e `nikto -Help` (ajuda).
- **Documentação oficial (repositório do projeto):** <https://github.com/sullo/nikto>

## Gobuster (conceito e uso autorizado)

- **O que é:** ferramenta de enumeração por força bruta de diretórios/arquivos (e outros modos) em servidores web — testa uma lista de caminhos prováveis para encontrar páginas não linkadas.
- **Para que serve (defesa):** descobrir, **no seu próprio servidor de treino**, páginas esquecidas (painéis, backups, arquivos de configuração expostos) antes que alguém de fora descubra.
- **Quando usar:** somente em laboratório/alvo autorizado, com listas pequenas e ritmo moderado. Em site de terceiro, isso é enumeração não autorizada.
- **Dificuldade:** iniciante/intermediário.
- **Documentação oficial (repositório do projeto):** <https://github.com/OJ/gobuster>

## Defesa correspondente

- Siga o OWASP Top 10 e a Cheat Sheet Series ao desenvolver: <https://cheatsheetseries.owasp.org>
- Remova páginas/arquivos esquecidos, desative listagem de diretórios e páginas de erro verbosas.
- Cabeçalhos de segurança, cookies com flags adequadas, validação de entrada e consultas parametrizadas.
- Teste suas próprias aplicações em ambiente de homologação, com escopo e janela definidos.
