# Referências — DNA origami e criptografia molecular

Baixado em 30/12/2026.

## Arquivos nesta pasta

| Arquivo | Descrição |
|---|---|
| `wisna_2025_dna_origami_cryptography_natcomm.pdf` | Artigo principal (Nature Communications, 2025) — 17 páginas |
| `wisna_2023_biorxiv_preprint_v3.pdf` | Preprint do mesmo trabalho (bioRxiv, v3) — 26 páginas |

## Citação (ABNT)

WISNA, G. B. M. et al. **High-speed 3D DNA PAINT and unsupervised clustering for
unlocking 3D DNA origami cryptography**. *Nature Communications*, v. 16, 2025.
DOI: 10.1038/s41467-025-66338-y.

## Resumo técnico da metodologia

### O que a chave é (e o que não é)

A chave não está na sequência ATGC. Está no **arranjo geométrico** do DNA origami:
o scaffold M13mp18 (7.249 nt, fita simples) é dobrado por centenas de staple strands
em formas determinadas (retângulo 2D — RRO — ou cuboctaedro 3D em wireframe). O número
de caminhos de dobramento auto-avoiding (self-avoiding polygon enumeration) é um problema
aberto; a estimativa de Zhang et al. é de **>700 bits** para o M13mp18 2D, o que
potencialmente supera o AES por um fator > 2^31. Os autores esperam chaves ainda maiores
em 3D (maior complexidade de roteamento e interlaçamento).

### Três chaves, três camadas

1. **Scaffold routing** (a principal) — como a fita longa é roteada e interlaçada;
   estimativa >700 bits.
2. **Pattern key** — bits (0/1) posicionados nos vértices/arestas do template: 4 bits
   para o número, 3 para a posição (máx. 8 caracteres), 5 bits de marcadores de
   alinhamento (3 preenchidos, 2 vazios) para quebrar a simetria rotacional xy.
   Na demonstração anterior com 24 spots, ~84 bits.
3. **Docking key** — a sequência de docking de 8 nt (4^8 combinações = 16 bits) que
   define onde as imager strands do DNA-PAINT vão se ligar.

Os autores deixam claro que (2) e (3) são camadas extras: a segurança real vem do
roteamento do scaffold.

### Leitura (readout)

- **DNA-PAINT de super-resolução em alta velocidade** — imager strands fluoróforos
  ligam e desligam das docking strands; cada localização individual é um ponto. A
  localização é obtida em resolução de ~10 nm, com aquisição em ~24 min e eficiência
  de ~90% na detecção dos spots.
- **Clustering não supervisionado (k-means)** — os centróides localizados são
  agrupados e atribuídos aos bits; em seguida, um template matching por mínimos
  quadrados alinha o padrão lido ao template esperado (com redundância de bits
  para corrigir erros).
- **Simulação oxDNA** — usada porque o origami 3D tem flexibilidade conformacional;
  o alinhamento 3D dos dados de DNA-PAINT é feito contra a estrutura média relaxada.

### Desempenho

- Acurácia de decriptação de **70–89%** (até 89%), mesmo com a flexibilidade do
  origami 3D.
- Demonstração 3D: data "0407" cifrada num cuboctaedro; distância entre bits
  empilhados no eixo z de 65–70 nm; 43.510 quadros adquiridos.
- Sem a staple strand key, o padrão permanece oculto; sem a sequência de docking,
  o DNA-PAINT simplesmente não revela o padrão.

## Conexão com o TCC (CKU)

- Lá: chave **geométrica/física** — a entropia vem do espaço de configuração
  molecular. Aqui: chave **estatística** — a entropia vem da distribuição alélica
  nos loci STR (H∞ ~13,61 bits no perfil de 5 loci), derivada por Argon2id com
  salt aleatório de 16 bytes.
- Mesmo problema de fundo: a entropia disponível é finita e inferior aos 256 bits
  do AES-256. Eles compensam com espaço de configuração físico; o TCC compensa
  com KDF (Argon2id, t=3, m=64 MiB, p=1).
- A ideia de "chave escondida na dobra" é parente conceitual da esteganografia
  molecular — vale um parágrafo comparativo na discussão.
- Para a Fase 2 (23 loci + indels + pós-quântico): o argumento dos autores sobre
  custo energético/limitação de semicondutores é paralelo ao seu argumento sobre
  limites de latência e hardware modesto.

## Artigo complementar (não baixado — paywall)

XIA, P. et al. **DNA Helix Bundle-Encoded Multi-Bit Information Readout by
Sapphire-Supported Nanopores**. *Advanced Functional Materials*, v. 16,
art. 11514, 2025. DOI: 10.1002/adfm.202523998.
(A Wiley retornou HTTP 403 ao PDF; verificar acesso pela biblioteca ou contato
com os autores.)

## Divulgação

- ASU News: https://news.asu.edu/20260128-science-and-technology-dna-shapes-designed-store-and-protect-information
- SciTechDaily: https://scitechdaily.com/storing-the-internet-in-dna-scientists-say-its-closer-than-you-think
- R7 (PT-BR): https://noticias.r7.com/fala-ciencia/tecnologia-transforma-dna-em-midia-digital-ultrassegura-20022026
