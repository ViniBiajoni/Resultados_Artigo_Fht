# Resumo das Melhorias - Gráficos FHT Refinados

**Data:** 2026-12-14 18:15  
**Pasta de saída:** \graficos_multicasos_refinado/\

---

## ✅ Especificações Implementadas

### 1. ✓ Mesma Escala Vertical (Y) por Tipo

**IEEE 30-Bus:**
- max_y = **11,956** (mesmo para todos os 3 casos)
- max_x = **51**
- x_step = **5**

**IEEE 118-Bus:**
- max_y = **21,691** (mesmo para todos os 4 casos)
- max_x = **57**
- x_step = **5**

**Resultado:** Gráficos do mesmo tipo agora podem ser comparados visualmente lado a lado com escalas idênticas.

---

### 2. ✓ Eixo X: Mesmo Passo, Iniciando em 1

**PMF (barras):**
- Eixo X começa em **1** (não em 0)
- Passo uniforme: **5** para ambos os tipos
- Ticks: 1, 6, 11, 16, 21, 26, ...

**CDF (linhas):**
- Eixo X começa em **0** (mantido para incluir CDF(0) = 0)
- Continuum natural da função acumulada

---

### 3. ✓ SEM Títulos

**Antes:**
\\\
"PMF - ieee30_81med_v3"
"(81 measurements, R=2.70, 100,000 simulations)"
\\\

**Depois:**
- **Nenhum título** nos gráficos
- Apenas labels dos eixos

---

### 4. ✓ SEM Moldura Completa

**Removidos:**
- \spines['top']\ → invisible
- \spines['right']\ → invisible

**Mantidos:**
- \spines['bottom']\ → visible (eixo X)
- \spines['left']\ → visible (eixo Y)

**Resultado:** Aparência limpa, foco nos dados.

---

### 5. ✓ CDF Comparativo: Símbolos Diferentes

**IEEE 30-Bus:**
- 🔵 Círculo (**○**) → MS-1 (81 med., v3)
- 🔺 Triângulo up (**△**) → MS-2 (77 med., conc. v3)
- 🔲 Quadrado (**□**) → MS-3 (43 med., PSCC)

**IEEE 118-Bus:**
- 🔵 Círculo (**○**) → High Criticality
- 🔺 Triângulo up (**△**) → Low Criticality
- 🔲 Quadrado (**□**) → Conservative High
- 🔶 Diamante (**◇**) → Conservative Low

**Implementação:**
\\\python
SIMBOLOS_CDF = {
    'ieee30_81med_v3': ('o', 'circle'),
    'ieee30_77med_conc_v3': ('^', 'triangle up'),
    'ieee30_43med_PSCC': ('s', 'square'),
    'ieee118_high_criticality': ('o', 'circle'),
    'ieee118_low_criticality': ('^', 'triangle up'),
    'ieee118_conservative_high_criticality': ('s', 'square'),
    'ieee118_conservative_low_criticality': ('D', 'diamond'),
}
\\\

---

### 6. ✓ CDF Comparativo: SEM Legenda no Gráfico

**Antes:**
- Legenda dentro do gráfico (canto superior direito)

**Depois:**
- **Nenhuma legenda** no gráfico
- Legenda em arquivo separado: \LEGENDA.md\

---

### 7. ✓ Fonte Maior no Eixo Y

**Configuração:**
\\\python
plt.rcParams['ytick.labelsize'] = 14  # Era 10
plt.rcParams['xtick.labelsize'] = 12  # Era 10
plt.rcParams['axes.labelsize'] = 14   # Era 11
\\\

**Resultado:** Labels do eixo Y mais legíveis para publicação.

---

## 📊 Arquivos Gerados

### PMF Individuais (7 casos)
1. \ieee30_81med_v3_pmf.png\
2. \ieee30_77med_conc_v3_pmf.png\
3. \ieee30_43med_PSCC_pmf.png\
4. \ieee118_high_criticality_pmf.png\
5. \ieee118_low_criticality_pmf.png\
6. \ieee118_conservative_high_criticality_pmf.png\
7. \ieee118_conservative_low_criticality_pmf.png\

### CDF Individuais (7 casos)
1. \ieee30_81med_v3_cdf.png\
2. \ieee30_77med_conc_v3_cdf.png\
3. \ieee30_43med_PSCC_cdf.png\
4. \ieee118_high_criticality_cdf.png\
5. \ieee118_low_criticality_cdf.png\
6. \ieee118_conservative_high_criticality_cdf.png\
7. \ieee118_conservative_low_criticality_cdf.png\

### CDFs Comparativos (2 arquivos)
1. \comparison_cdf_ieee30.png\ (3 casos sobrepostos)
2. \comparison_cdf_ieee118.png\ (4 casos sobrepostos)

### Documentação
- \LEGENDA.md\ → Mapeamento símbolo → caso + cores

**Total:** **17 arquivos** (14 PNG + 1 MD + 2 comparativos)

---

## 📐 Especificações Técnicas

### Resolução
- **300 DPI** (publication-ready)
- Formato: PNG

### Dimensões
- Largura: 10 polegadas
- Altura: 6 polegadas
- Tamanho final: ~3000 x 1800 pixels

### Tipografia
- Font family: Default matplotlib (DejaVu Sans)
- Tamanhos:
  - Eixos: **14 pt**
  - Ticks Y: **14 pt**
  - Ticks X: **12 pt**

### Grid
- Apenas horizontal (\xis='y'\)
- Alpha: 0.3
- Estilo: linha sólida

---

## 📝 Arquivo LEGENDA.md

Contém 3 tabelas:

1. **IEEE 30-Bus:** Símbolo → Caso
2. **IEEE 118-Bus:** Símbolo → Caso
3. **Cores por Caso:** Caso → Cor Hex

**Uso recomendado:**
> Incluir conteúdo de LEGENDA.md como tabela no paper/relatório quando mencionar os gráficos CDF comparativos.

---

## 🔄 Comparação: Antes vs Depois

| Aspecto | Antes | Depois |
|---------|-------|--------|
| **Escala Y** | Independente por caso | Unificada por tipo |
| **Eixo X (PMF)** | Variável | Fixo, começa em 1 |
| **Título** | Sim | **Não** |
| **Moldura** | Completa (4 lados) | Apenas L-shape |
| **CDF símbolos** | Apenas linhas | **Linhas + símbolos** |
| **CDF legenda** | Dentro do gráfico | **Arquivo .md** |
| **Fonte Y** | 10 pt | **14 pt** |

---

## ✅ Checklist de Conformidade

- [x] Mesma escala Y por tipo (IEEE 30 vs IEEE 118)
- [x] Eixo X: mesmo passo, inicia em 1 (PMF)
- [x] SEM títulos
- [x] SEM moldura completa (apenas L-shape)
- [x] CDF comparativo: símbolos diferentes
- [x] CDF comparativo: SEM legenda no gráfico
- [x] Fonte maior no eixo Y (14 pt)
- [x] Legenda em arquivo .md separado
- [x] Resolução 300 DPI
- [x] Grid apenas horizontal

---

## 📂 Estrutura de Pastas

\\\
Testes_Fht/
├── graficos_multicasos_refinado/          ← NOVA PASTA
│   ├── ieee30_81med_v3_pmf.png
│   ├── ieee30_81med_v3_cdf.png
│   ├── ieee30_77med_conc_v3_pmf.png
│   ├── ieee30_77med_conc_v3_cdf.png
│   ├── ieee30_43med_PSCC_pmf.png
│   ├── ieee30_43med_PSCC_cdf.png
│   ├── ieee118_high_criticality_pmf.png
│   ├── ieee118_high_criticality_cdf.png
│   ├── ieee118_low_criticality_pmf.png
│   ├── ieee118_low_criticality_cdf.png
│   ├── ieee118_conservative_high_criticality_pmf.png
│   ├── ieee118_conservative_high_criticality_cdf.png
│   ├── ieee118_conservative_low_criticality_pmf.png
│   ├── ieee118_conservative_low_criticality_cdf.png
│   ├── comparison_cdf_ieee30.png
│   ├── comparison_cdf_ieee118.png
│   └── LEGENDA.md                         ← Mapeamento símbolo → caso
│
└── graficos_multicasos_versao_artigo/     ← PASTA ANTIGA (manter para referência)
\\\

---

## 🎨 Paleta de Cores

| Caso | Nome Curto | Cor | Hex |
|------|------------|-----|-----|
| MS-1 | 81 med. v3 | Azul claro | #6BAED6 |
| MS-2 | 77 med. conc. v3 | Laranja | #FD8D3C |
| MS-3 | 43 med. PSCC | Verde | #74C476 |
| IEEE 118 High | High crit. | Vermelho | #FC4E2A |
| IEEE 118 Low | Low crit. | Roxo | #9E9AC8 |
| IEEE 118 Cons. High | Cons. high | Marrom | #A1887F |
| IEEE 118 Cons. Low | Cons. low | Rosa | #EC407A |

---

## 🚀 Como Usar

### Para Paper/Artigo
1. Use gráficos individuais (PMF ou CDF) de \graficos_multicasos_refinado/\
2. Cite cores/símbolos usando tabela de \LEGENDA.md\
3. Exemplo de citação:
   > "Figure 3 shows the CDF comparison for IEEE 30-bus cases. Circle (○) represents MS-1 (81 measurements), triangle up (△) represents MS-2 (77 measurements), and square (□) represents MS-3 (43 measurements). See Table 1 for complete legend."

### Para Apresentação
1. Use gráficos comparativos: \comparison_cdf_ieee30.png\ ou \comparison_cdf_ieee118.png\
2. Adicione slide com tabela de \LEGENDA.md\
3. Destaque símbolos com laser pointer

---

## 📧 Script de Geração

**Arquivo:** \gerar_graficos_refinados.py\

**Executar novamente:**
\\\ash
python gerar_graficos_refinados.py
\\\

**Tempo de execução:** ~30 segundos

---

**Gerado em:** 2026-12-14 18:15:52  
**Status:** ✅ Todas as especificações implementadas
