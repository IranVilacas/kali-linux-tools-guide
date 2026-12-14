# Como falar deste projeto em entrevista

Guia para apresentar o projeto com honestidade, sem exagerar experiência. Recrutadores valorizam clareza, ética e vontade de aprender — não lista de ferramentas decorada.

## O que este projeto é (e o que não é)

- **É:** um guia de estudos organizado por categoria, com documentação oficial verificada, foco em laboratório próprio, defesa e testes autorizados.
- **Não é:** experiência profissional em pentest, certificação ou prova de que você já invadiu sistemas. Nunca afirme isso se não for verdade.

## Frase de abertura sugerida

> "Montei um repositório de estudos sobre ferramentas do Kali Linux organizado por área — reconhecimento, rede, web, senhas, forense, engenharia reversa, wireless e relatórios. Para cada ferramenta, documentei para que serve, quando é usada em laboratório ou defesa e linkei a documentação oficial. Meu foco é entender a técnica para defender melhor, praticando só em laboratório próprio e plataformas de treino."

## Perguntas prováveis e como responder

**"Você sabe usar o Kali Linux?"**
Explique o que já praticou de verdade no laboratório (ex.: inventário com Nmap nas suas VMs, análise de tráfego no Wireshark, testes em Juice Shop/WebGoat locais) e o que ainda está estudando. Seja específico e honesto sobre o nível.

**"Qual a diferença entre um scanner e um teste manual?"**
Scanner (ZAP, Nikto) encontra problemas conhecidos em escala, mas gera falsos positivos e não entende lógica de negócio. Teste manual (Burp Suite, revisão) confirma impacto e acha falhas de autorização/lógica. Os dois se complementam.

**"Como você prioriza uma vulnerabilidade?"**
Mencione CVSS como referência de severidade, combinada com exposição real e impacto no negócio — não só o número.

**"O que você faria ao encontrar uma falha em um sistema da empresa?"**
Documentar, não explorar além do necessário, comunicar pelo canal adequado e ajudar na correção e no reteste. Isso demonstra ética profissional.

**"Como isso se conecta com desenvolvimento/suporte?"**
Segurança no ciclo de desenvolvimento: validação de entrada, controle de acesso no servidor, armazenamento correto de senhas, logs e hardening. Conecte com sua formação em Sistemas de Informação e com o que já fez em projetos.

## O que evitar

- Dizer que tem certificações ou experiência que não tem.
- Falar em "invadir", "hackear Wi-Fi do vizinho" ou qualquer prática sem autorização — mesmo como brincadeira.
- Listar 50 ferramentas sem saber explicar 3 delas em profundidade.
- Prometer que "garante" a segurança de um sistema.

## O que reforçar

- Laboratório isolado, snapshots e prática apenas autorizada.
- Mentalidade defensiva: para cada técnica, a defesa correspondente.
- Documentação e relatório claros (achado, impacto, recomendação, reteste).
- Aprendizado contínuo com fontes oficiais (OWASP, NIST, documentação dos projetos).
