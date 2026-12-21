# GuardAI: DIO Agent especializado em análise de phishing

Projeto do Bootcamp Santander – Cibersegurança do Zero à Prática (DIO), evoluindo o DIO Agent para atuar como mentor defensivo de cibersegurança.

## Especialização escolhida

Escolhi **phishing** como melhoria.

O agente passa a analisar mensagens suspeitas como um profissional de segurança faria em uma primeira triagem: pergunta contexto, identifica sinais, avalia impacto, probabilidade e severidade e orienta uma sequência rápida e segura de ações.

Sinais principais trabalhados:

- urgência artificial;
- remetente ou link suspeito;
- pedidos fora do padrão.

Impactos considerados:

- roubo de identidade;
- esvaziamento de contas financeiras;
- invasão de contas e fraude contra terceiros.

Sequência segura orientada pela skill:

1. Não clique em links.
2. Não baixe anexos.
3. Não responda nem ligue para o remetente.
4. Confirme por canal oficial conhecido.
5. Denuncie, bloqueie e avise quem também possa ter recebido.

## Arquivos criados ou alterados

- `skills/phishing-analysis/SKILL.md`: roteiro que o agente segue para analisar phishing.
- `skills/phishing-analysis/README.md`: explicação da skill para pessoas.
- `agent/knowledge/security-basics.md`: fundamentos de vulnerabilidade, ameaça, risco, tríade CIA, phishing e boas práticas.
- `agent/persona.md`: trecho de especialização GuardAI para phishing.
- `AGENTS.md`: linha na tabela de skills apontando para `skills/phishing-analysis/SKILL.md`.
- `examples/cenario-phishing-ficticio.md`: cenário inventado de laboratório, sem link real, com análise esperada.

## Como rodar no harness

1. Baixe ou clone este repositório.
2. Abra a pasta do projeto no harness, na pasta que contém `AGENTS.md`.
3. Se usar Hermes, rode o comando dentro da pasta do projeto, para ele encontrar os arquivos.
4. Peça uma análise usando o cenário fictício em `examples/cenario-phishing-ficticio.md` ou descreva uma mensagem suspeita sem colar senha, código ou dado financeiro.

Exemplo de prompt:

> Recebi uma mensagem dizendo que minha conta será bloqueada hoje e pedindo senha e código. O remetente parece estranho. Analise o risco e me oriente com segurança.

## Melhoria escolhida

A melhoria foi padronizar a análise de phishing sempre no mesmo formato: resumo, sinais observados, impacto, probabilidade, severidade, o que fazer agora, o que não fazer e próxima confirmação segura.

Isso ajuda a comparar casos e evita resposta genérica. O agente não acessa link suspeito, não pede segredo do usuário e não ajuda a criar golpe.

## O que aprendi

Aprendi que uma skill não é um programa: é um roteiro em Markdown que muda o comportamento do agente. Também aprendi que segurança não é só ferramenta; em phishing, o fator humano é central, e a defesa precisa combinar atenção aos sinais, confirmação por canal oficial, MFA, senhas únicas e resposta rápida quando algo já foi clicado ou informado.
