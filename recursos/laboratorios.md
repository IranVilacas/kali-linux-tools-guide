# Laboratórios de prática

Ambientes feitos para praticar legalmente. Regra de ouro: **dentro da plataforma/laboratório, siga as regras dela; fora, só com autorização por escrito.**

## Plataformas guiadas (navegador)

### TryHackMe
- **O que é:** plataforma de treinamento com salas guiadas e máquinas virtuais no navegador, do iniciante ao avançado. Há muito conteúdo gratuito; trilhas completas podem exigir assinatura.
- **Site oficial:** <https://tryhackme.com/>
- **Dica:** comece pelas trilhas de fundamentos (redes, Linux, web) antes de salas ofensivas.

### Hack The Box Academy
- **O que é:** plataforma de aprendizado estruturado da Hack The Box, com módulos por nível e trilhas por função. Parte do conteúdo é gratuita (módulos iniciais); o restante usa créditos/assinatura.
- **Introdução oficial:** <https://help.hackthebox.com/en/articles/12256202-introduction-to-htb-academy>
- **FAQ oficial:** <https://academy.hackthebox.com/faq>

### PortSwigger Web Security Academy
- **O que é:** laboratórios gratuitos e guiados de segurança web, feitos para usar com o Burp Suite. Excelente para aprender OWASP Top 10 na prática.
- **Site oficial:** <https://portswigger.net/web-security>

## Aplicações vulneráveis para rodar localmente

Rode **somente** no seu laboratório isolado (localhost/rede host-only). Nunca exponha à internet: elas são inseguras de propósito.

### OWASP Juice Shop
- **O que é:** aplicação web moderna e intencionalmente insegura (Node.js/Express/Angular), com desafios de vários níveis cobrindo o OWASP Top 10 e além.
- **Página oficial do projeto:** <https://owasp.github.io/www-project-juice-shop/>
- **Guia oficial gratuito:** <https://pwning.owasp-juice.shop>

### OWASP WebGoat
- **O que é:** aplicação deliberadamente insegura em Java, com lições interativas de segurança web. O próprio projeto avisa: ao rodá-la, sua máquina fica vulnerável — desconecte da internet e mantenha o acesso restrito a localhost.
- **Página oficial do projeto:** <https://owasp.org/projects/webgoat>

### DVWA (Damn Vulnerable Web Application)
- **O que é:** aplicação PHP/MariaDB intencionalmente vulnerável, clássica para estudo, com níveis de segurança ajustáveis. O projeto alerta para **nunca** colocá-la em hospedagem pública ou servidor exposto à internet.
- **Repositório oficial:** <https://github.com/digininja/DVWA>

## Montando seu laboratório local

1. VM do Kali em rede **host-only/interna**, com snapshot limpo.
2. Segunda VM (ou containers na rede isolada) com Juice Shop/WebGoat/DVWA.
3. Sem rota para a internet durante os exercícios; atualizações em janela separada.
4. Caderno de laboratório: objetivo, passos, resultado, defesa correspondente e um mini-relatório no formato de [08 — Relatórios e defesa](../docs/08-relatorios-e-defesa.md).
