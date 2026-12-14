# 07 — Wireless (Wi-Fi)

Redes Wi-Fi são um alvo clássico porque o sinal atravessa paredes. Este capítulo é **conceitual e defensivo**: entender a ameaça para configurar bem o seu roteador. Testar rede Wi-Fi de vizinhos, empresas ou qualquer rede que não seja sua, sem autorização, é ilegal — mesmo que a senha pareça "fácil".

## Aircrack-ng (apenas conceito)

- **O que é:** suíte de auditoria de redes sem fio (monitoramento, teste e análise de protocolos WEP/WPA/WPA2-PSK).
- **O que ela demonstra:** protocolos antigos (WEP, WPA/TKIP) são quebrados; WPA2-PSK com senha fraca pode ser atacado offline a partir de material capturado; senhas longas e aleatórias tornam isso inviável na prática.
- **O que este guia não faz:** não traz passo a passo de captura, desautenticação ou quebra de senha. Se for estudar a suíte na prática, use um roteador de laboratório seu, isolado, com dispositivos seus.
- **Dificuldade:** intermediário/avançado.
- **Documentação oficial:** <https://www.aircrack-ng.org/documentation.html>

## Defesa WPA2/WPA3

A Wi-Fi Alliance recomenda configurar redes para **WPA3** sempre que possível. O WPA3-Personal usa SAE, que resiste a ataques de dicionário offline, e traz *forward secrecy*; redes WPA3 também exigem Protected Management Frames (PMF).

- Página oficial de segurança da Wi-Fi Alliance: <https://www.wi-fi.org/security>
- Documento oficial de opções de implantação do WPA3 (PDF): <https://www.wi-fi.org/system/files/WPA3_Deployment_Options_Highlights_202602.pdf>

Checklist para a sua rede (casa ou laboratório):

- [ ] WPA3-Personal (ou WPA2/WPA3 em transição apenas enquanto houver dispositivo antigo; prefira separar SSIDs se necessário).
- [ ] Senha longa, única e aleatória (frase-senha com várias palavras ou gerada por gerenciador de senhas).
- [ ] WPS desativado.
- [ ] Firmware do roteador atualizado; troque a senha de administração padrão.
- [ ] Rede de visitantes separada, com isolamento de clientes.
- [ ] Desative serviços de administração remota que você não usa.
- [ ] Em empresa: WPA3-Enterprise/WPA2-Enterprise com autenticação individual (802.1X) em vez de senha compartilhada.

## Conceitos para estudar

- Diferença entre WEP, WPA, WPA2 (CCMP/AES) e WPA3 (SAE, PMF).
- Por que senha fraca é o elo fraco do WPA2-PSK e como o SAE do WPA3 muda esse cenário.
- Segmentação: IoT e visitantes em rede separada da rede principal.
