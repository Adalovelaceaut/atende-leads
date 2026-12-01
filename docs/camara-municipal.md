# Camara Municipal - Guia de configuracao

Exemplo em `exemplos/negocio-camara.json` para atendimento ao cidadao.

## FAQ incluido

- Requerimentos e protocolos
- Datas e pauta de sessoes ordinarias
- Ouvidoria (reclamacoes, sugestoes, denuncias)
- Projetos de lei e votacoes
- Contato de gabinetes
- Horario de funcionamento
- Transparencia e licitacoes

## Adaptando ao municipio

1. Troque token_gestor e codigo da equipe por valores seguros.
2. Ajuste horarios, endereco e e-mails.
3. Para varios vereadores, adicione um colaborador por gabinete.

## Recursos opcionais

- cerebro.tipo: "anthropic" com CEREBRO_API_KEY para perguntas abertas.
- Evolution API para WhatsApp real (guia em guia/).
- Telegram para notificar a equipe (TELEGRAM_BOT_TOKEN).
