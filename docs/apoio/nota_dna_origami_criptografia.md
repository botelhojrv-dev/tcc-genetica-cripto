# Nota de leitura: DNA origami como chave criptográfica

**Referência:** WISNA, G. B. M. et al. *High-speed 3D DNA PAINT and unsupervised
clustering for unlocking 3D DNA origami cryptography*. Nature Communications,
v. 16, 2025. DOI: 10.1038/s41467-025-66338-y.

**Arquivo:** `docs/referencias/wisna_2025_dna_origami_cryptography_natcomm.pdf`

**Uso previsto:** subseção 4.8 (ou nota em 4.5/4.6) — contraste com a biometria
criptográfica clássica e com a esteganografia molecular.

---

## 1. O argumento central do artigo

A criptografia moderna repousa sobre a dificuldade de problemas matemáticos:
a segurança de uma chave é proporcional ao tamanho do espaço de busca que um
adversário precisa enumerar. Wisna e colaboradores (2025) propõem transpor esse
princípio para o domínio molecular: em vez de cifrar **com** a sequência de
nucleotídeos, cifram **na geometria** de uma nanoestrutura de DNA. O segredo não
é o texto ATGC — é o arranjo tridimensional que a molécula assume ao ser dobrada.

O substrato é o DNA origami: uma fita simples longa (o scaffold do bacteriófago
M13mp18, com 7.249 nucleotídeos) é dobrada por centenas de oligonucleotídeos
curtos (staple strands) em formas geometricamente determinadas — um retângulo
2D (RRO) ou um cuboctaedro 3D em wireframe. O número de caminhos de dobramento
auto-evitantes (*self-avoiding polygon enumeration*) é um problema matemático
em aberto; a estimativa de Zhang et al. é de **espaço de chaves superior a 700
bits** para o scaffold M13mp18 em 2D — o que, segundo os autores, superaria o
AES por um fator maior que 2³¹. Em 3D, a complexidade de roteamento e de
interlaçamento das staple strands elevaria ainda mais esse espaço.

## 2. As três camadas de chave

O protocolo combina três chaves, hierarquicamente desiguais:

1. **Roteamento do scaffold** (a chave principal) — a própria trajetória da fita
   longa no template, com interlaçamentos e posições das staple strands;
   estimativa >700 bits.
2. **Chave de padrão (*pattern key*)** — bits (0/1) posicionados nos vértices
   ou arestas do template: 4 bits para o número, 3 bits para a posição (máximo
   de 8 caracteres cifráveis) e 5 bits de marcadores de alinhamento (3
   preenchidos, 2 vazios) para quebrar a simetria rotacional no plano xy. Na
   demonstração anterior com 24 sítios, a chave de padrão era de ~84 bits.
3. **Chave de acoplamento (*docking key*)** — a sequência de 8 nucleotídeos que
   define onde as *imager strands* do DNA-PAINT se ligam; 4⁸ combinações
   equivalentes a 16 bits.

Os autores são explícitos: as camadas (2) e (3) são reforços, não a medida
principal de segurança — o peso criptográfico reside no roteamento do scaffold.

## 3. A leitura: DNA-PAINT e agrupamento não supervisionado

A decriptação ocorre por **DNA-PAINT de super-resolução em alta velocidade**
(*DNA points accumulation for imaging in nanoscale topography*): imager strands
marcadas com fluoróforo ligam-se transitoriamente às docking strands e cada
localização individual é registrada. A aquisição atinge resolução de ~10 nm em
cerca de 24 minutos, com eficiência de detecção de ~90% dos sítios.

Sobre os dados de localização aplica-se **k-means clustering** não supervisionado
para atribuir centróides aos bits do padrão; em seguida, um alinhamento por
minimização de distâncias de mínimos quadrados (template matching) compara o
padrão lido ao esperado, com redundância de bits para correção de erros.

Como o origami 3D possui flexibilidade conformacional, os autores recorrem a
**simulações oxDNA** para obter a estrutura média relaxada e orientar o
alinhamento tridimensional. A acurácia de decriptação fica entre **70% e 89%**
(no máximo 89%), mesmo com essa flexibilidade — número que os autores consideram
compatível com a proposta.

## 4. Demonstração 3D

A prova de conceito em três dimensões cifrou a data "0407" (4 de julho) em um
cuboctaedro de wireframe: 4 bits para número, 3 para posição e 5 de alinhamento
distribuídos nos vértices, com 43.510 quadros adquiridos e distância de 65–70 nm
entre bits empilhados no eixo z. Sem a staple strand key, o padrão permanece
oculto; sem o conhecimento da sequência de docking, o DNA-PAINT simplesmente
não revela o padrão.

## 5. Aproximação com a presente pesquisa

A comparação é instrutiva justamente porque as duas propostas partem do mesmo
problema — a entropia disponível de um substrato biológico é finita e inferior
aos 256 bits do AES — e respondem de modos opostos.

Neste trabalho (CKU), a chave é **estatística**: sua imprevisibilidade provém da
distribuição alélica nos loci STR (H∞ = 13,61 bits; 17,7 bits no espaço canônico),
e a Argon2id (t = 3, m = 64 MiB, p = 1) não cria entropia — compra custo
computacional, multiplicando por ~162.000× o esforço de enumeração. Lá, a chave
é **geométrica**: a entropia provém do espaço de configuração molecular, do
número de caminhos de dobramento de uma molécula — sem qualquer função de
derivação. Nos dois casos, o limite é de espaço de chaves, não de resistência
criptográfica; o que difere é de onde a imprevisibilidade é extraída.

A distinção de modelo de ameaça também merece registro. No protocolo de DNA
origami, o adversário que desconhece o roteamento não consegue ler a informação
(é uma forma de esteganografia molecular); não há quantificação de min-entropia
nem modelagem do adversário que conheça distribuições populacionais. No CKU,
o adversário é explicitamente aquele que conhece as frequências públicas e
enumera genótipos por ordem decrescente de probabilidade — razão pela qual a
min-entropia é a medida correta. As duas propostas não competem: a esteganografia
molecular responde a "como esconder", a derivação por KDF responde a "como
transformar um identificador em segredo explorável".

Cabe ainda notar a direção inversa de revogabilidade. A CKU herda a
irrevogabilidade do DNA (mitigada pelo modelo híbrido com fator secreto
substituível); a chave de DNA origami é, por construção, substituível — basta
sintetizar novo conjunto de staple strands —, o que aproxima sua gestão de
prática de rotação de chaves ordinária.

## 6. Ressalvas de leitura

- A acurácia de 70–89% é inferior à de um canal de comunicação livre de erros;
  os autores a tratam como piso para redundância e correção, não como objeção.
- A estimativa de >700 bits é uma provisão matemática sobre enumeração de
  polígonos auto-evitantes — um problema em aberto —, não um valor medido.
- Trata-se de protocolo experimental em escala de laboratório; não há afirmação
  de viabilidade industrial imediata.
- O artigo complementar do mesmo grupo (Xia et al., *Advanced Functional
  Materials*, v. 16, art. 11514, 2025; DOI 10.1002/adfm.202523998) trata do
  eixo de armazenamento e leitura por nanoporos de safira; não foi incorporado
  a esta nota por estar sob paywall.
