# 05 — Forense digital e resposta a incidentes

Forense é investigar **com método e preservação de evidências**: trabalhar sobre cópias, registrar hashes, documentar cada passo (cadeia de custódia) e não alterar o material original. Pratique com imagens e arquivos de treino criados por você ou de laboratórios oficiais.

Referência de processo: **NIST SP 800-61 Rev. 3** (abril de 2025), que organiza a resposta a incidentes a partir das funções do NIST Cybersecurity Framework 2.0 e substitui a Rev. 2:
<https://nvlpubs.nist.gov/nistpubs/specialpublications/NIST.SP.800-61r3.pdf>

## Autopsy / The Sleuth Kit

- **O que são:** o Autopsy é a interface gráfica de investigação forense; o The Sleuth Kit (TSK) é o conjunto de ferramentas/biblioteca de linha de comando por baixo dele, para analisar imagens de disco e sistemas de arquivos.
- **Para que serve:** abrir uma imagem de disco de treino, navegar em arquivos (inclusive apagados recuperáveis), montar linha do tempo, buscar palavras-chave e gerar relatório do caso.
- **Quando usar (laboratório/defesa):** em imagem de disco criada para estudo, para praticar triagem e documentação. Em incidente real, apenas com autorização e processo formal.
- **Dificuldade:** iniciante/intermediário (interface guiada; interpretação exige estudo).
- **Documentação oficial:** <https://www.sleuthkit.org/autopsy/>
- **Recurso de estudo:** *Autopsy User's Guide*: <https://wiki.sleuthkit.org/Autopsy-Users-Guide/>

## Volatility 3

- **O que é:** framework de forense de memória (RAM): analisa uma imagem de memória para listar processos, conexões e outros artefatos do sistema no momento da captura.
- **Para que serve:** entender o que estava rodando em uma máquina — útil em resposta a incidentes para identificar processos suspeitos em um dump de memória de treino.
- **Quando usar:** apenas com imagens de memória de laboratório ou coletadas com autorização e processo adequado.
- **Dificuldade:** intermediário/avançado.
- **Documentação oficial:** <https://volatility3.readthedocs.io/en/latest/>
- **Repositório oficial:** <https://github.com/volatilityfoundation/volatility3>
- **Recurso de estudo:** documentação em PDF gerada pelo projeto: <https://volatility3.readthedocs.io/_/downloads/en/stable/pdf/>

## binwalk

- **O que é:** ferramenta de análise de firmware/arquivos binários que identifica arquivos e dados embutidos dentro de outros arquivos.
- **Para que serve:** triagem de um firmware ou binário de treino: descobrir se há sistemas de arquivos, arquivos compactados ou certificados embutidos.
- **Quando usar:** em firmware/arquivos seus ou de laboratório. Extrair conteúdo de firmware de terceiros pode envolver direitos autorais e termos de uso — verifique antes.
- **Cuidados:** extração executa utilitários externos sobre dados não confiáveis; faça em VM isolada, sem privilégios desnecessários.
- **Dificuldade:** intermediário.
- **Documentação oficial (repositório do projeto):** <https://github.com/ReFirmLabs/binwalk>
- **Página no Kali:** <https://www.kali.org/tools/binwalk/>

## strings

- **O que é:** utilitário do GNU Binutils que imprime sequências de caracteres legíveis dentro de um arquivo binário.
- **Para que serve:** triagem rápida de um arquivo de treino: mensagens, caminhos, URLs e nomes de funções podem revelar o propósito do programa sem executá-lo.
- **Quando usar:** sempre sobre cópia, em laboratório. Nunca execute um binário desconhecido só para "ver o que acontece" fora de VM isolada.
- **Dificuldade:** iniciante.
- **Comando básico e seguro:** `strings --help` e, em arquivo de treino, `strings arquivo-de-treino | head`.
- **Documentação oficial (manual):** <https://man7.org/linux/man-pages/man1/strings.1.html>

## ExifTool

- **O que é:** ferramenta para ler (e escrever) metadados de arquivos: fotos (EXIF/GPS), documentos, áudio e vídeo.
- **Para que serve:** verificar o que um arquivo revela — por exemplo, se uma foto sua carrega localização GPS antes de publicá-la; em forense de treino, montar linha do tempo a partir de metadados.
- **Cuidados:** metadados podem ser alterados; trate como pista, não como prova isolada. Ao remover metadados, trabalhe sobre cópia.
- **Dificuldade:** iniciante.
- **Comando básico e seguro:** `exiftool -ver` (versão) e `exiftool foto-de-treino.jpg` (ler metadados).
- **Documentação oficial:** <https://exiftool.org/exiftool_pod2.html>
- **Recurso de estudo:** documentação completa em PDF: <https://exiftool.org/ExifTool.pdf>

## Boas práticas de resposta (resumo)

1. **Preparar:** inventário, backups testados, contatos e plano antes do incidente.
2. **Detectar e analisar:** logs, alertas e triagem sem destruir evidências.
3. **Conter:** isolar o afetado (rede/conta) para parar o dano.
4. **Erradicar e recuperar:** remover a causa, restaurar de fonte confiável, trocar credenciais envolvidas.
5. **Melhorar:** registrar lições aprendidas e ajustar controles — etapa contínua, como reforça o NIST SP 800-61 Rev. 3.
