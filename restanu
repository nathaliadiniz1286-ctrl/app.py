import streamlit as st
import pandas as pd
import os
from datetime import date

st.set_page_config(page_title="Controle do Restaurante", layout="centered")

st.title("📊 Controle Diário do Restaurante")

# Nome do arquivo de histórico
HISTORICO_FILE = "historico_restaurante.csv"

# Carregar histórico se já existir
if os.path.exists(HISTORICO_FILE):
    historico = pd.read_csv(HISTORICO_FILE)
else:
    historico = pd.DataFrame(columns=[
        "Data", "Faturamento", "Custos Variáveis", "Custos Fixos", "Lucro"
    ])

# Entrada de dados
st.subheader("Faturamento")
dinheiro = st.number_input("Faturamento em dinheiro (R$)", min_value=0.0, step=1.0)
pix = st.number_input("Faturamento em PIX (R$)", min_value=0.0, step=1.0)
cartao = st.number_input("Faturamento em cartão (R$)", min_value=0.0, step=1.0)

faturamento_total = dinheiro + pix + cartao

st.subheader("Custos Variáveis")
ingredientes = st.number_input("Ingredientes (R$)", min_value=0.0, step=1.0)
bebidas = st.number_input("Bebidas (R$)", min_value=0.0, step=1.0)
embalagens = st.number_input("Embalagens (R$)", min_value=0.0, step=1.0)

custos_variaveis = ingredientes + bebidas + embalagens

st.subheader("Custos Fixos (valor diário)")
aluguel = st.number_input("Aluguel (R$)", min_value=0.0, step=1.0)
agua_luz_gas = st.number_input("Água/Luz/Gás (R$)", min_value=0.0, step=1.0)
salarios = st.number_input("Salários (R$)", min_value=0.0, step=1.0)

custos_fixos = aluguel + agua_luz_gas + salarios

# Cálculo do lucro
lucro = faturamento_total - (custos_variaveis + custos_fixos)

st.markdown("---")
st.subheader("📈 Resultado do Dia")

if lucro > 0:
    st.success(f"Hoje o restaurante teve **LUCRO de R${lucro:.2f}** ✅")
elif lucro < 0:
    st.error(f"Hoje o restaurante teve **PREJUÍZO de R${abs(lucro):.2f}** ❌")
else:
    st.warning("Hoje o restaurante ficou no **ZERO a ZERO** ⚖️")

# Botão para salvar no histórico
if st.button("💾 Salvar resultado do dia"):
    novo_registro = pd.DataFrame([{
        "Data": date.today().strftime("%d/%m/%Y"),
        "Faturamento": faturamento_total,
        "Custos Variáveis": custos_variaveis,
        "Custos Fixos": custos_fixos,
        "Lucro": lucro
    }])
    historico = pd.concat([historico, novo_registro], ignore_index=True)
    historico.to_csv(HISTORICO_FILE, index=False)
    st.success("✅ Registro salvo no histórico!")

# Mostrar histórico se existir
if not historico.empty:
    st.markdown("---")
    st.subheader("📒 Histórico do Mês")
    st.dataframe(historico)

    # Resumo mensal
    st.markdown("### 📊 Resumo do Mês")
    resumo = historico[["Faturamento", "Custos Variáveis", "Custos Fixos", "Lucro"]].sum()
    st.write(resumo)

    # Lucro total
    lucro_total = resumo["Lucro"]
    if lucro_total > 0:
        st.success(f"No mês, o restaurante está com **LUCRO acumulado de R${lucro_total:.2f}** ✅")
    elif lucro_total < 0:
        st.error(f"No mês, o restaurante está com **PREJUÍZO acumulado de R${abs(lucro_total):.2f}** ❌")
    else:
        st.warning("No mês, o restaurante está **empatado (zero a zero)** ⚖️")
