# ADR-001 — Monólito Laravel com Blade

- **Status:** Accepted
- **Data:** 2019-04-02

## Contexto
O MVP para três clínicas tinha três meses. A equipe já entregava em PHP/Laravel e o painel precisava sobretudo de formulários e listagens.

## Opções consideradas
- Monólito PHP/Laravel com páginas Blade renderizadas no servidor.
- Back-end Node e SPA React: descartados pela falta de vivência da equipe na combinação, pela curva de aprendizado e pelo custo de manter dois projetos no prazo.

## Decisão
Usar um monólito Laravel e renderizar o painel em Blade, sem front-end separado. Os commits de 01/04 mostram trabalho inicial; a data acima é da decisão registrada em ata em 02/04.

## Consequências
- **Positivas:** aproveita a experiência da equipe e evita manter API e front separados no MVP.
- **Negativas:** a ata reconhece que um front mais rico poderia exigir reavaliar a decisão. **Needs Input:** não há registro de um custo concreto atribuído ao Blade na janela inicial.

## Evidências
- [Ata do kickoff, §2 — Stack](../../contexto/atas/2019-04-02-kickoff-tecnico.md#2-stack-e-forma-de-construir-o-sistema).
- `c5c258b` (skeleton Laravel 5.8) e `92b00f0` (remoção do front do skeleton), ambos de 2019-04-01; [layout Blade atual](../../resources/views/layouts/painel.blade.php).
