# RetroPort64

### Pesquisa Independente em Retrocomputação e Engenharia de Software

[English Version](README.md)

## Sobre o Projeto

RetroPort64 é um projeto independente de pesquisa tecnológica dedicado à portabilidade de software, recompilação estática e otimização de desempenho em arquiteturas de hardware de gerações anteriores.

A iniciativa busca explorar os limites de processamento, renderização gráfica e gerenciamento de memória em sistemas com recursos computacionais restritos.

## Áreas de Pesquisa

- Engenharia reversa.
- Recompilação estática.
- Arquitetura de processadores.
- Otimização de CPU.
- Renderização gráfica nativa.
- Processamento de sprites e texturas.
- Gerenciamento de memória e cache.
- Processamento e sincronização de áudio.
- Telemetria e análise de desempenho.
- Desenvolvimento assistido por inteligência artificial.

## Objetivos

- Investigar os limites de hardware de gerações anteriores.
- Desenvolver metodologias eficientes de otimização.
- Reduzir gargalos computacionais.
- Estabelecer metodologias reproduzíveis de benchmark.
- Documentar experimentos, resultados e decisões técnicas.
- Compartilhar conhecimentos originais com a comunidade.
- Preservar o conhecimento adquirido durante o desenvolvimento.

## Tecnologias Utilizadas

- C / C++
- Python
- Arquitetura MIPS
- Linux / WSL
- Git
- Análise de dados
- Inteligência artificial

## Status do Projeto

**Pesquisa e desenvolvimento ativos.**

As prioridades atuais são a otimização da execução nativa, aceleração gráfica, redução do consumo de memória e melhoria da taxa de quadros em tempo real.

## Atualização de pesquisa — 19 de dezembro de 2026

**NR64L VRAM é a nova base de desenvolvimento de KOF94 para N64.** Com áudio ativo, atingiu o recorde de **50,758 FPS** nos quadros 3.601 a 4.800 da demo original, um ganho de 0,166 FPS sobre a NR64D.

| Versão | FPS na demonstração final |
|---|---:|
| NR63D | 42,340 |
| NR63E | 42,497 |
| NR63F | 42,811 |
| NR63G | 43,622 |
| NR64C | 50,251 |
| NR64D | 50,592 |
| NR64F | 50,258 |
| NR64G AUDIO_OFF | 51,875 |
| NR64H AUDIOFIX | 47,930 |
| NR64K IDLE22 | 50,565 |
| **NR64L VRAM** | **50,758** |

O Ares renderizou os 4.800 quadros do FULL BENCH, com média de 54,286 FPS no teste completo. A pior janela caiu de 25,876 para 25,830 FPS. Os 51,875 FPS da NR64G são de um diagnóstico sem áudio. Ainda falta medir o desempenho em partidas manuais e no console físico. Veja os [resultados detalhados](benchmarks/PERFORMANCE_RESULTS.md).

## Atualização de pesquisa — 13 de dezembro de 2026

A NR61C NATIVE CACHE ultrapassou 40 FPS na média da demonstração final. Todos os 4.800 quadros foram renderizados no Ares, com 8 MiB de memória.

| Indicador | NR60P | NR61B | NR61C |
|---|---:|---:|---:|
| FPS geral (1–3.600) | 53,46 | 53,69 | 53,35 |
| FPS na demonstração final (3.601–4.800) | 37,73 | 39,03 | **41,27** |
| Preparação gráfica na demonstração final | 12,70 ms | 11,86 ms | 10,48 ms |
| Tempo por quadro na demonstração final | 26,51 ms | 25,62 ms | 24,23 ms |
| Pior janela de 120 quadros | 24,16 FPS | 24,15 FPS | 22,56 FPS |

A NR61B ampliou o compositor RSP para inversões de tiles; a NR61C ampliou o processamento por paletas e otimizou operações de cache. A tela final do benchmark voltou a funcionar, e os dois hashes calculados pela CPU coincidem com os checkpoints registrados da NR60M. Isso não comprova equivalência integral. A pior janela e o FPS geral regrediram em relação à NR61B.

A NR61B é a última base explicitamente aprovada; a NR61C é a candidata mais recente. A NR61A permanece um experimento não aprovado. A meta imediata é 45 FPS na média da demonstração final; a meta de longo prazo é 59,19 FPS. Os cenários alternativos, as partidas manuais e o hardware físico ainda precisam ser avaliados.

Consulte os [resultados detalhados](benchmarks/PERFORMANCE_RESULTS.md) e o [roadmap](ROADMAP.md).

## Demonstração em vídeo — PlayerNetti Games

Confira a demonstração do projeto KOF94 para N64 no canal PlayerNetti Games.

[![KOF94 N64 — PlayerNetti Games](https://img.youtube.com/vi/fW-5Ddp-Dvw/hqdefault.jpg)](https://www.youtube.com/watch?v=fW-5Ddp-Dvw)

[Assistir no YouTube](https://www.youtube.com/watch?v=fW-5Ddp-Dvw)

## Metodologia de Desenvolvimento

O projeto utiliza uma abordagem experimental baseada em:

1. Identificação de gargalos.
2. Coleta de métricas.
3. Formulação de hipóteses.
4. Implementação de melhorias.
5. Testes comparativos.
6. Validação de resultados.
7. Documentação técnica.
8. Controle de regressões.

## Propriedade Intelectual

Este repositório destina-se exclusivamente à documentação técnica original e a materiais de pesquisa desenvolvidos de forma independente, sujeitos à revisão de publicação.

Não são distribuídos jogos comerciais, ROMs, BIOS proprietárias, códigos comerciais, sprites, músicas ou outros conteúdos protegidos sem autorização.

O projeto não possui vínculo, patrocínio ou endosso de fabricantes de hardware ou editoras de jogos comerciais.

Consulte nossa [Política de Publicação e Propriedade Intelectual](PUBLICATION_POLICY.md).

## Responsável pelo Projeto

**Giovane Benetti — Brasil**

Analista de Dados Sênior, pesquisador independente em engenharia de software e entusiasta da retrocomputação.

## Início das Pesquisas

Novembro de 2026.

---

RetroPort64 — Pesquisa, conhecimento e inovação aplicada à retrocomputação.
