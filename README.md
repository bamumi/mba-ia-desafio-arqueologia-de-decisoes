# Horalis: arqueologia das decisões

Esta entrega reconstrói decisões históricas e documenta o sistema que existe no código. A aplicação, as configurações, os testes, os rastros e o histórico original permanecem intactos.

## Por onde começar

- [ADRs e linha do tempo](docs/adrs/README.md): decisões, relações, lacunas e candidatos avaliados no histórico de 2019 a 2025.
- [HLD atual](docs/HLD.md): retrato do código de referência `683762f`, separado de relatos históricos de produção.
- [C1: contexto](docs/c4/horalis-c1.puml), [C2: contêineres](docs/c4/horalis-c2.puml) e [C3: componentes](docs/c4/horalis-c3.puml).
- [Enunciado original](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762f/README.md).

## Como a investigação foi conduzida

Usei ChatGPT com agentes de trabalho para separar as eras da investigação dos ADRs e, em paralelo, mapear o estado atual do código. Git foi a referência para estado, datas e histórico. Atas, Slack, e-mail e postmortem trouxeram o contexto que os commits não registravam. PlantUML e Mermaid foram usados para verificar a representação dos diagramas, não como evidência histórica.

Comecei pelo [mapa dos rastros](contexto/LEIA-ME.md), fiz uma linha do tempo dos commits e cruzei os candidatos com o material escrito. Cada decisão teve de passar pelos 3 Es: estrutural, evidente e estável. Depois redigi ADRs, sincronizei as relações com o índice e conferi o HLD e os diagramas no código atual. Tratei data de decisão, data de implementação e data de relato como evidências diferentes.

## Prompts utilizados

Trechos adaptados dos prompts usados na investigação:

```text
Investigue as decisões de uma era sem editar as fontes. Para cada candidata,
traga o hash, data, caminho e trecho do rastro que sustenta a conclusão.
Separe motivo, alternativas e consequências; se não houver fonte, marque
Needs Input. Sugira também candidatos excluídos e aplique os 3 Es.
```

```text
Reconstrua a arquitetura do HEAD a partir do código e da configuração,
sem tomar o documento de 2019 como retrato atual. Confira contêineres,
interfaces e protocolos. Separe configuração local comprovada de relatos
históricos de produção; alinhe HLD e os três níveis de C4.
```

## O que a revisão corrigiu

- Um primeiro rascunho de arquitetura tratava Redis para fila e sessões como uma afirmação geral. Cruzar as variáveis do perfil local, a configuração e o histórico separou o que o checkout comprova do que os rastros contam sobre produção.
- Na leitura da lista de espera, o nome `AvisarListaEspera` sugeriu envio ao paciente. O corpo do listener mostrou que ele atualiza a fila e registra o evento, sem chamar WhatsApp ou SMS. O HLD não atribui ao listener uma notificação externa.
- Na comparação dos motivos da unificação, o relato posterior sobre redução do RDS não substituiu a ata da decisão. A economia foi efeito relatado; a fonte contemporânea registra a migração longa e o deploy em estados mistos como problema de origem. A divergência ficou na ADR-014.
- Uma primeira leitura do relato de 2021 chamou o serviço S3 local de MinIO. O Compose atual usa Adobe S3Mock. A descrição atual foi corrigida; a proposta antiga permanece apenas como registro histórico.
