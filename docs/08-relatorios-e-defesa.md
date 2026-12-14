# 08 — Relatórios e defesa

Encontrar uma falha é metade do trabalho. A outra metade — a que gera valor e emprego — é **documentar com clareza, priorizar por risco e recomendar a correção**. Treine isso em cada exercício de laboratório.

## Como documentar um achado

Estrutura simples e profissional:

1. **Título:** curto e específico (ex.: "Painel administrativo acessível sem autenticação na aplicação de treino").
2. **Resumo:** o que é, onde está e por que importa, em 2–3 frases.
3. **Escopo e autorização:** alvo, ambiente (laboratório), data e limites do teste.
4. **Evidência:** capturas e registros mínimos para reproduzir, sem expor dados sensíveis desnecessários.
5. **Impacto:** o que um atacante poderia fazer e quem seria afetado.
6. **Severidade:** use CVSS como referência (abaixo), explicando as escolhas.
7. **Recomendação:** correção concreta e, se possível, referência (OWASP Cheat Sheet correspondente).
8. **Reteste:** após a correção, confirme e registre o resultado.

## CVSS

O **Common Vulnerability Scoring System (CVSS)**, mantido pela FIRST, é o padrão para pontuar a severidade de vulnerabilidades (0 a 10) a partir de métricas como vetor de ataque, complexidade, privilégios e impacto. A versão atual é a **4.0**.

- Especificação oficial: <https://www.first.org/cvss/specification-document>
- Guia do usuário oficial: <https://www.first.org/cvss/v4-0/user-guide>
- Calculadora oficial: <https://www.first.org/cvss/calculator/v4-0>

Lembrete: CVSS mede severidade técnica, não risco completo do negócio. Priorize combinando CVSS com exposição real, dados envolvidos e facilidade de correção.

## OWASP Top 10

Documento de conscientização com os riscos mais críticos em aplicações web. A edição atual é a **2025** (a oitava edição), que substitui a de 2021:

- <https://top10.owasp.org/2025/>
- Página do projeto: <https://owasp.github.io/www-project-top-ten/>

Use o Top 10 como mapa de estudo e de revisão de código — não como checklist completa de segurança. Para método de teste, use o WSTG (<https://wstg.owasp.org/>); para correção, a Cheat Sheet Series (<https://cheatsheetseries.owasp.org>).

## Hardening — checklist defensivo geral

- [ ] Sistema e aplicações atualizados; remova o que não usa.
- [ ] Princípio do menor privilégio: contas e serviços só com o acesso necessário.
- [ ] Autenticação forte: senhas longas/únicas, MFA, armazenamento com Argon2/bcrypt.
- [ ] HTTPS em tudo, certificados válidos, HSTS e cabeçalhos de segurança.
- [ ] Validação de entrada, consultas parametrizadas e codificação de saída (anti-injeção/XSS).
- [ ] Controle de acesso verificado no servidor em cada requisição.
- [ ] Logs centralizados, monitoramento e alertas; relógio sincronizado (NTP).
- [ ] Backups automáticos, testados e com cópia isolada/offline.
- [ ] Segmentação de rede e firewall negando por padrão.
- [ ] Segredos fora do código (variáveis de ambiente/cofre), nunca no Git.
- [ ] Plano de resposta a incidentes conhecido pela equipe (ver NIST SP 800-61 Rev. 3 em [05](05-forense-e-resposta.md)).

## Ética no reporte

- Achou algo fora do escopo autorizado? Pare, não explore e comunique pelo canal adequado.
- Divulgação responsável: avise o dono, dê prazo razoável para correção e não publique detalhes que coloquem usuários em risco.
- Nunca acesse, copie ou divulgue dados de terceiros encontrados em um teste.
