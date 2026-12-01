# BOOTCAMP


# ==========================================
# DESAFIO 2 - ESTATISTICA COM PYTHON
# BASE DE DADOS METEOROLOGICOS
# ==========================================

import pandas as pd
import matplotlib.pyplot as plt
from google.colab import files

# 1. ENVIAR A PLANILHA
print("Envie sua planilha meteorologica:")
arquivo = files.upload()
nome_arquivo = list(arquivo.keys())[0]

# 2. CARREGAR A BASE
if nome_arquivo.endswith((".xlsx", ".xls")):
    df = pd.read_excel(nome_arquivo)
else:
    df = pd.read_csv(nome_arquivo, sep=None, engine="python")

# 3. LIMPAR NOMES DAS COLUNAS
df.columns = (
    df.columns.astype(str)
    .str.replace("\ufeff", "", regex=False)
    .str.strip()
)

# 4. REMOVER COLUNA ANTIGA VALOR_PAGO, SE EXISTIR
df = df.drop(columns=["valor_pago"], errors="ignore")

print("\nBASE CARREGADA!")
print("Linhas:", len(df))
print("Colunas:", df.columns.tolist())

# 5. COLUNAS NECESSARIAS
colunas_necessarias = [
    "leitura_id",
    "estacao_id",
    "data_hora",
    "temperatura_c",
    "umidade_pct",
    "precipitacao_mm",
    "velocidade_vento_kmh",
    "pressao_hpa"
]

# 6. VERIFICAR COLUNAS
print("\n=== VERIFICACAO DAS COLUNAS ===")

for coluna in colunas_necessarias:
    if coluna not in df.columns:
        print(f"COLUNA AUSENTE: {coluna}")
    else:
        print(f"OK: {coluna}")

colunas_ausentes = [
    coluna for coluna in colunas_necessarias
    if coluna not in df.columns
]

if colunas_ausentes:
    raise ValueError(
        "Confira os nomes das colunas. "
        f"Colunas ausentes: {colunas_ausentes}. "
        f"Colunas encontradas: {df.columns.tolist()}"
    )

# 7. MANTER SOMENTE AS COLUNAS DA ATIVIDADE
df = df[colunas_necessarias].copy()

# 8. CONVERTER DADOS NUMERICOS
colunas_numericas = [
    "temperatura_c",
    "umidade_pct",
    "precipitacao_mm",
    "velocidade_vento_kmh",
    "pressao_hpa"
]

for coluna in colunas_numericas:
    df[coluna] = pd.to_numeric(df[coluna], errors="coerce")

# 9. CONVERTER DATA E HORA
df["data_hora"] = pd.to_datetime(
    df["data_hora"], errors="coerce"
)

# 10. VERIFICAR VALORES VAZIOS
print("\n=== VALORES VAZIOS ===")

vazios = df.isna().sum()

for coluna, quantidade in vazios.items():
    if quantidade > 0:
        print(f"ATENCAO: {coluna} possui {quantidade} valores vazios")
    else:
        print(f"OK: {coluna} sem valores vazios")

# 11. VERIFICAR DUPLICADOS
print("\n=== DUPLICADOS ===")
print("Linhas duplicadas:", df.duplicated().sum())
print("IDs de leitura duplicados:", df["leitura_id"].duplicated().sum())

# 12. ESTATISTICAS DESCRITIVAS
print("\n=== ESTATISTICAS DESCRITIVAS ===")
display(df[colunas_numericas].describe())

# 13. MEDIA, MEDIANA E DESVIO PADRAO
print("\n=== TENDENCIA CENTRAL E DISPERSAO ===")

for coluna in colunas_numericas:
    dados = df[coluna].dropna()

    if len(dados) > 0:
        print(f"\n{coluna}")
        print("Media:", round(dados.mean(), 2))
        print("Mediana:", round(dados.median(), 2))
        print("Desvio padrao:", round(dados.std(), 2))
        print("Minimo:", round(dados.min(), 2))
        print("Maximo:", round(dados.max(), 2))

# 14. IDENTIFICAR POSSIVEIS DISCREPANCIAS
print("\n=== POSSIVEIS DISCREPANCIAS ===")

for coluna in colunas_numericas:
    dados = df[coluna].dropna()

    if len(dados) >= 4:
        q1 = dados.quantile(0.25)
        q3 = dados.quantile(0.75)
        iqr = q3 - q1

        limite_inferior = q1 - 1.5 * iqr
        limite_superior = q3 + 1.5 * iqr

        suspeitos = dados[
            (dados < limite_inferior) |
            (dados > limite_superior)
        ]

        print(f"{coluna}: {len(suspeitos)} possiveis discrepancias")
    else:
        print(f"{coluna}: dados insuficientes")

# 15. GRAFICO DE DISTRIBUICAO DA TEMPERATURA
temperaturas = df["temperatura_c"].dropna()

if len(temperaturas) > 0:

    minimo = temperaturas.min()
    maximo = temperaturas.max()
    media = temperaturas.mean()

    plt.figure(figsize=(10, 6))

    plt.hist(temperaturas, bins=20, edgecolor="black")

    plt.axvline(
        minimo, linestyle="--",
        label=f"Minimo: {minimo:.2f} C"
    )

    plt.axvline(
        maximo, linestyle="--",
        label=f"Maximo: {maximo:.2f} C"
    )

    plt.axvline(
        media, color="red", linewidth=2,
        label=f"Media: {media:.2f} C"
    )

    plt.title("Distribuicao das Temperaturas")
    plt.xlabel("Temperatura (C)")
    plt.ylabel("Quantidade de leituras")
    plt.legend()
    plt.grid(alpha=0.3)
    plt.show()

# 16. COMPARAR TEMPERATURA POR ESTACAO
print("\n=== TEMPERATURA POR ESTACAO ===")

comparacao = df.groupby("estacao_id")[
    "temperatura_c"
].agg(["count", "mean", "median", "std", "min", "max"])

display(comparacao)

# 17. GRAFICO DE MEDIA POR ESTACAO
medias = df.groupby("estacao_id")["temperatura_c"].mean()

medias.plot(
    kind="bar",
    figsize=(10, 5),
    edgecolor="black"
)

plt.title("Temperatura Media por Estacao")
plt.xlabel("Estacao")
plt.ylabel("Temperatura Media (C)")
plt.xticks(rotation=45)
plt.grid(axis="y", alpha=0.3)
plt.tight_layout()
plt.show()

# 18. GRAFICO DE DESVIO PADRAO
desvios = df.groupby("estacao_id")["temperatura_c"].std()

desvios.plot(
    kind="bar",
    figsize=(10, 5),
    edgecolor="black"
)

plt.title("Variacao de Temperatura por Estacao")
plt.xlabel("Estacao")
plt.ylabel("Desvio Padrao (C)")
plt.xticks(rotation=45)
plt.grid(axis="y", alpha=0.3)
plt.tight_layout()
plt.show()

# 19. CONCLUSAO
print("\n=== CONCLUSAO DA ANALISE ===")
print("Base meteorologica analisada com sucesso.")
print("Coluna valor_pago removida, se existia.")
print("Estatisticas e graficos gerados.")
print("Analise concluida!")


import pandas as pd

# Carregar os dois arquivos

df_estacoes = pd.read_csv("estacoes (4).csv")

df_leituras = pd.read_csv("leituras (3).csv")

# Conferir os dados

print("ESTAÇÕES:")

print(df_estacoes.shape)

print(df_estacoes.columns.tolist())

print("\nLEITURAS:")

print(df_leituras.shape)

print(df_leituras.columns.tolist())

# Base principal para análise

df = df_leituras.copy()

print("\nBASE DE LEITURAS CARREGADA!")

print(df.shape)

print(df.head())
 
