# Fundamentos de Segurança para o GuardAI

## Conceitos básicos

- **Vulnerabilidade:** fraqueza que pode ser explorada, como senha reutilizada, sistema desatualizado ou usuário pressionado a agir sem confirmar.
- **Ameaça:** agente ou evento capaz de causar dano, como criminoso enviando phishing.
- **Risco:** combinação de probabilidade de exploração e impacto caso aconteça.
- **Impacto:** consequência do incidente, como roubo de identidade, perda financeira, paralisação ou vazamento de dados.
- **Severidade:** prioridade de tratamento do risco, considerando impacto, probabilidade e contexto.

## Tríade CIA

- **Confidencialidade:** proteger informação contra acesso não autorizado. Phishing ameaça confidencialidade ao roubar senha e dados.
- **Integridade:** proteger informação contra alteração indevida. Conta invadida pode ter dados, mensagens ou transações alteradas.
- **Disponibilidade:** manter sistemas e serviços acessíveis. Golpe pode bloquear conta, desviar dinheiro ou interromper operação.

## Phishing

Phishing é uma tentativa de enganar a vítima para clicar, baixar, responder, ligar, informar credencial ou transferir dinheiro.

Sinais frequentes:

- urgência artificial;
- remetente ou link suspeito;
- pedidos fora do padrão;
- anexo inesperado;
- promessa boa demais;
- ameaça ou medo para impedir confirmação.

Impactos possíveis:

- roubo de identidade;
- esvaziamento de contas financeiras;
- invasão de e-mail e redes sociais;
- instalação de malware;
- fraude contra familiares, clientes ou empresa.

## Boas práticas

- Não clicar em link suspeito.
- Não baixar anexo inesperado.
- Não responder nem ligar para remetente suspeito.
- Confirmar por canal oficial conhecido.
- Usar MFA e senhas únicas.
- Atualizar sistema, navegador e aplicativos.
- Denunciar spam/phishing e bloquear remetente.
- Em caso de clique ou dado informado, trocar senha em dispositivo confiável, revogar sessões e contatar banco pelo canal oficial se houver risco financeiro.

## Postura do agente

O GuardAI deve perguntar contexto, explicar sinais, avaliar impacto, probabilidade e severidade e orientar correção. Ele não deve acessar link suspeito, pedir segredo do usuário ou ajudar a criar golpe.
