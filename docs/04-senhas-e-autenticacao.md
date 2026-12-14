# 04 — Senhas e autenticação

Esta categoria existe para entender **como senhas são atacadas para defendê-las melhor**. Este guia não traz tutoriais de ataque a contas. O foco é: hashing, políticas de senha, MFA e o que fazer quando uma base de credenciais vaza.

Conceitos essenciais:

- **Hash ≠ criptografia:** senhas devem ser armazenadas com função de hash lenta e com *salt* único por usuário (ex.: Argon2, bcrypt, scrypt). Hash rápido sem salt (MD5, SHA-1 "puro") é inadequado para senhas.
- **Senha longa e única** por serviço, gerenciador de senhas e **MFA** (preferencialmente aplicativo autenticador ou chave de segurança) são as defesas mais eficazes para o usuário.
- **Rate limiting, bloqueio progressivo e detecção de credential stuffing** são defesas do lado do servidor.
- Vazou uma base? Force troca de senha, revogue sessões/tokens e avise os usuários.

## John the Ripper

- **O que é:** ferramenta clássica de auditoria de senhas: a partir de hashes **que você possui legitimamente** (por exemplo, de um sistema seu ou de um exercício de laboratório), ela testa se as senhas são fracas/previsíveis.
- **Para que serve (defesa):** uma equipe pode auditar a própria base (com autorização formal) para encontrar senhas fracas e forçar a troca antes de um vazamento virar invasão.
- **Quando usar:** apenas com hashes seus/de laboratório criados para estudo. Nunca com hashes vazados de terceiros para acessar contas.
- **Dificuldade:** intermediário.
- **Documentação oficial:** <https://www.openwall.com/john/>

## Hashcat

- **O que é:** ferramenta de recuperação/auditoria de hashes acelerada por GPU, muito usada em auditorias autorizadas e pesquisa.
- **Para que serve (defesa):** demonstrar, em laboratório, por que hash rápido sem salt cai em minutos e por que Argon2/bcrypt com custo adequado muda o jogo. É um argumento prático para convencer um time a migrar o armazenamento de senhas.
- **Quando usar:** somente com hashes de laboratório criados por você para estudo comparativo.
- **Dificuldade:** intermediário/avançado.
- **Documentação oficial:** <https://hashcat.net/hashcat/>

## Hydra (apenas utilidade e defesa)

- **O que é:** ferramenta conhecida por automatizar tentativas de login em serviços de rede.
- **Por que conhecer:** para entender a ameaça que suas defesas precisam barrar — força bruta online e credential stuffing.
- **Defesas que neutralizam esse tipo de ataque:** MFA, rate limiting por conta e por IP, bloqueio/atraso progressivo, CAPTCHA adaptativo, senhas longas e únicas, monitoramento de logins anômalos e alertas ao usuário.
- **O que este guia não faz:** não ensina a atacar logins. Testar a resistência do **seu** sistema deve ser feito em laboratório, de forma controlada e documentada.
- **Dificuldade:** intermediário (conceito); a defesa é o que importa aqui.
- **Documentação oficial (repositório do projeto):** <https://github.com/vanhauser-thc/thc-hydra>

## Checklist defensivo de autenticação

- [ ] Senhas armazenadas com Argon2/bcrypt/scrypt + salt único.
- [ ] MFA disponível (e obrigatório para contas administrativas).
- [ ] Rate limiting e bloqueio progressivo no login.
- [ ] Mensagens de erro genéricas (não revelar se o e-mail existe).
- [ ] Recuperação de senha com token de uso único e expiração curta.
- [ ] Sessões com expiração, revogação ao trocar a senha e cookies `HttpOnly`/`Secure`/`SameSite`.
- [ ] Monitoramento e alerta de logins incomuns.
