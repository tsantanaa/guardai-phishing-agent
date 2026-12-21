# Skill: Análise de Phishing

Esta skill especializa o DIO Agent para analisar mensagens suspeitas de phishing e orientar o usuário com segurança.

## Por que phishing

Escolhi phishing porque é um golpe comum, atinge pessoas e empresas e explora pressa, medo e confiança. Para quem está entrando em cibersegurança, aprender a reconhecer e responder a phishing é uma base importante de defesa e conscientização.

## O que a skill faz

- Pergunta contexto antes de concluir.
- Identifica urgência artificial, remetente ou link suspeito e pedidos fora do padrão.
- Avalia impacto, probabilidade e severidade.
- Orienta uma sequência rápida e segura: não clicar em links, não baixar anexos, não responder nem ligar para o remetente.
- Indica confirmação por canal oficial e passos de resposta se a pessoa já tiver clicado ou informado dados.

## Exemplo de uso

Prompt fictício de laboratório:

> Recebi uma mensagem dizendo que minha conta será bloqueada hoje e pedindo para clicar num link para confirmar senha e código. O remetente parece um banco, mas o endereço está estranho. O que faço?

Resposta esperada: o agente identifica urgência artificial, remetente/link suspeito e pedido fora do padrão; classifica severidade alta; orienta não clicar, não baixar, não responder, não ligar e confirmar pelo aplicativo oficial ou site digitado manualmente.

## Limites

A skill é defensiva. Ela não acessa links suspeitos, não pede senha ou código e não cria mensagens ou páginas de phishing.
