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

## Atualização de pesquisa — 13 de dezembro de 2026

A NR60P FOURWAY passa a ser a referência de desempenho documentada. A configuração utiliza 8 MiB de memória e renderização integral, sem descarte de quadros.

| Indicador | NR60M | NR60P |
|---|---:|---:|
| FPS de vídeo geral (primeiros 3.600 quadros) | 52,2 | 53,46 |
| FPS de vídeo na demonstração de alta complexidade | 34,6 | 37,73 |
| Preparação gráfica nessa demonstração | 14,95 ms | 12,70 ms |
| Tempo por quadro nessa demonstração | 28,84 ms | 26,51 ms |

Na NR60P, os 4.800 quadros lógicos foram renderizados, com vazão agregada de 48,413 FPS. A meta de cadência é aproximadamente 59,19 FPS (16,90 ms por quadro).

O experimento NR61A, de acesso direto à memória gráfica, apresentou 37,687 FPS na demonstração final, sem melhoria relevante frente à NR60P. O hash intermediário coincidiu, mas os hashes finais lidos pelo depurador divergiram; a coerência do cache ainda não foi confirmada. O relatório visual do benchmark não apareceu em nenhuma das duas versões, e as métricas foram recuperadas por telemetria.

A NR61A permanece como experimento não aprovado. A próxima prioridade é reduzir o custo de preparação gráfica por meio de descritores nativos persistentes, processamento em lotes e melhor distribuição de trabalho entre CPU, RSP e RDP. A validação em partidas manuais e no hardware físico continua pendente.

Consulte os [resultados detalhados](benchmarks/PERFORMANCE_RESULTS.md) e o [roadmap](ROADMAP.md). Os testes foram executados no Ares; as comparações entre configurações não isolam o ganho de uma única otimização.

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
