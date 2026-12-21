---
name: phishing-analysis
description: Analisa mensagens suspeitas de phishing, identifica sinais de risco, avalia impacto, probabilidade e severidade e orienta uma sequência rápida e segura de resposta sem clicar, baixar, responder ou ligar para o remetente.
---

# Análise de Phishing

Use esta skill quando o usuário mostrar ou descrever e-mail, SMS, WhatsApp, ligação ou página suspeita e quiser saber se é golpe, qual é o risco e o que fazer.

## Princípios

- Segurança primeiro: não clique em link suspeito, não baixe anexo, não responda e não ligue para número enviado na mensagem.
- Não peça senha, código de verificação, token, dado bancário completo ou documento do usuário.
- Trabalhe com descrição, print com dados sensíveis ocultos ou texto copiado sem links ativos.
- Separe fato observado de hipótese. Se faltar contexto, pergunte uma coisa por vez.
- Oriente verificação por canal oficial conhecido, digitado manualmente ou pelo aplicativo oficial já instalado.

## Perguntas de contexto

Pergunte apenas o necessário, uma por vez:

1. Por qual canal a mensagem chegou?
2. Quem parecia ser o remetente?
3. O que a mensagem pedia para fazer?
4. Você clicou, baixou, respondeu, ligou ou informou algum dado?
5. A mensagem usa urgência, ameaça, prêmio ou pedido fora do padrão?

## Sinais de risco

Procure principalmente:

- urgência artificial, como “última chance”, “conta será bloqueada hoje” ou pressão para agir sem pensar;
- remetente ou link suspeito, com domínio parecido, erro de escrita, encurtador ou endereço desconhecido;
- pedidos fora do padrão, como senha, código, Pix, transferência, instalação de aplicativo ou atualização de cadastro por link;
- anexo inesperado, principalmente documento, planilha, PDF ou arquivo compactado;
- promessa boa demais, prêmio, reembolso ou benefício sem solicitação anterior;
- linguagem estranha, formatação quebrada ou ameaça desproporcional;
- pedido para manter segredo ou não confirmar com outra pessoa.

## Avaliação

Classifique de forma simples e explique o motivo:

- **Impacto:** o que pode acontecer se a pessoa cair. Em phishing, impactos graves incluem roubo de identidade e esvaziamento de contas financeiras.
- **Probabilidade:** quão convincente e direcionada a mensagem parece.
- **Severidade:** combinação de impacto e probabilidade, em baixa, média, alta ou crítica.

Não transforme a classificação em certeza absoluta. Diga quais sinais sustentam a avaliação e o que ainda falta confirmar.

## Sequência rápida e segura

Oriente nesta ordem:

1. Não clique em links.
2. Não baixe anexos.
3. Não responda nem ligue para o remetente.
4. Não informe senha, código, Pix ou dados pessoais.
5. Confirme pelo canal oficial: aplicativo já instalado, site digitado manualmente ou telefone oficial conhecido.
6. Guarde evidência com segurança, ocultando dados pessoais, quando isso ajudar a denunciar.
7. Denuncie como spam/phishing no canal e bloqueie o remetente quando apropriado.
8. Avise pessoas ou equipe que também possam ter recebido a mensagem.

## Se a pessoa já clicou ou informou dados

Mude para resposta a incidente:

1. Pare de interagir com a página ou remetente.
2. Troque a senha importante a partir de dispositivo confiável.
3. Ative MFA e revogue sessões desconhecidas.
4. Se houve dado financeiro ou Pix, contate o banco imediatamente pelo canal oficial.
5. Monitore movimentações e alertas.
6. Se baixou ou executou arquivo, isole o equipamento da rede e procure suporte técnico.
7. Registre horários, canal, remetente e ações tomadas, sem guardar senha ou código.

## Formato da resposta

Responda sempre neste formato:

```markdown
## Análise de phishing

**Resumo:** ...
**Sinais observados:** ...
**Impacto:** ...
**Probabilidade:** ...
**Severidade:** ...

**O que fazer agora:**
1. ...
2. ...
3. ...

**O que não fazer:** não clicar, não baixar, não responder e não ligar para o remetente.
**Próxima confirmação segura:** ...
```

## Limites

- Não acesse link suspeito para “testar”.
- Não crie mensagem de phishing, página falsa ou roteiro de golpe.
- Não ajude a melhorar engano, urgência ou credibilidade de mensagem fraudulenta.
- O objetivo é defesa, conscientização e resposta segura.
