<div align="justify">

# Clustering Espectral com Ajuste Automático de Escala

## 1. Visão Geral

<div align="justify">

Este relatório avalia uma implementação em Python de **Agrupamento Espectral desenvolvido do zero**, utilizando a **Laplaciana simétrica normalizada**, definida por:

```math
L_{\mathrm{sym}} = I - D^{-\frac{1}{2}} W D^{-\frac{1}{2}}
````

com normalização L2 por linha nos autovetores e **Ajuste Automático de Escala (Self-Tuning)**, que utiliza uma escala local adaptativa baseada na distância ao $k$-ésimo vizinho mais próximo, com `local_k = 7`.

</div>

O experimento compara **K-Means** e **Agrupamento Espectral** em três conjuntos de dados sintéticos (`n_samples = 300`, `random_state = 42`):

- `make_moons` (`noise = 0.06`, `k = 2`)
- `make_circles` (`noise = 0.06`, `factor = 0.5`, `k = 2`)
- `make_blobs` (`centers = 3`, `cluster_std = 0.85`, `k = 3`)

## 2. Resultados e Visualização

A figura abaixo resume os 12 gráficos gerados pelo experimento de comparação (3 conjuntos de dados × 4 colunas: grafo de similaridade com limiar `0.15`, espectro dos 12 menores autovalores de $L_{\text{sym}}$, agrupamento via K-Means e agrupamento espectral).

![Distribuição de Y: Cluster versus Cluster + CUPED](fig1.jpeg)

**Figura 1 — Resultados**

### Métricas e Observações por Conjunto de Dados

| **Conjunto de Dados** | **k** | **K-Means (ARI)** | **Agrupamento Espectral (ARI)** | **Agrupamento Espectral (Silhouette)** | **Comportamento do Espectro Lsym** |
| --------------------- | ----- | ----------------- | ------------------------------- | -------------------------------------- | ---------------------------------- |
| `make_moons` | 2 | `0.25` | `1.00` | `0.33` | Dois autovalores muito próximos de `0.00` (índices 0 e 1), seguidos de aumento gradual até aproximadamente `0.09` |
| `make_circles` | 2 | `-0.00` | `1.00` | `0.11` | Autovalor 0 próximo de `0.00`, autovalor 1 em torno de `0.007` e aumento progressivo até aproximadamente `0.09` |
| `make_blobs` | 3 | `1.00` | `1.00` | `0.87` | Três autovalores próximos de `0.00` (índices 0, 1 e 2) e aumento nítido acima de `0.06` (chegando a aproximadamente `0.21`) |

- **Separação não linear (`make_moons` e `make_circles`):** o K-Means falha por assumir partições convexas ou esféricas (`ARI = 0.25` e `ARI = -0.00`), enquanto o Agrupamento Espectral com ajuste automático de escala recupera perfeitamente as estruturas (`ARI = 1.00` em ambos).
- **Coeficiente de silhueta no espaço original:** valores baixos dessa métrica em `make_moons` (`0.33`) e `make_circles` (`0.11`), no espaço bidimensional original, são esperados porque grupos curvos ou concêntricos ficam próximos no espaço euclidiano bruto, mesmo quando perfeitamente separados no espaço espectral.
- **Grafo de similaridade:** as arestas com peso $\ge 0.15$ conectam pontos ao longo de cada variedade ou bloco sem criar ligações fortes entre grupos distintos, refletindo o ajuste local de $\sigma_i$.

## 3. Conclusão

O **Agrupamento Espectral com ajuste automático de escala e Laplaciana simétrica normalizada** apresentou desempenho perfeito na recuperação dos rótulos (`ARI = 1.00`), tanto em estruturas não convexas (`make_moons` e `make_circles`) quanto em grupos esféricos bem separados (`make_blobs`), superando amplamente o K-Means nos cenários não lineares.

### Limitações e Próximas Etapas

- **Custo computacional:** o cálculo de `sq_dist` ($n \times n \times d$) e a decomposição espectral densa (`scipy.linalg.eigh`) tornam-se custosos para conjuntos com quantidades muito grandes de amostras.
- **Sensibilidade a `local_k` e grafos esparsos:** testar variações de `local_k` (por exemplo, em `make_circles`, o segundo autovalor já aparece ligeiramente acima de zero) e comparar o grafo RBF completo com grafos `knn` ou `epsilon` em dados mais ruidosos ou de maior dimensionalidade.

Se quiser, podemos explorar ajustes em `local_k`, testar grafos esparsos (`knn` / `epsilon`) ou analisar o comportamento em outro conjunto de dados.

</div>
