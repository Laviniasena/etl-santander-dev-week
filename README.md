# EXEMPLO COMPLETO DO DESAFIO ETL (sem API)

import pandas as pd

# =====================
# 1. EXTRAÇÃO (E)
# =====================

usuarios = [
    {"nome": "Ana Bezerra", "conta": "12345-6", "cartao": "9999 8888 7777 6666"},
    {"nome": "Carlos Silva", "conta": "78910-1", "cartao": "5555 4444 3333 2222"},
    {"nome": "Marcos Lima", "conta": "11121-3", "cartao": "1111 2222 3333 4444"},
]

# =====================
# 2. TRANSFORMAÇÃO (T)
# =====================

def gerar_mensagem(usuario):
    return f"""
Olá {usuario['nome']},
Obrigado por participar da Santander Dev Week!
Sua conta {usuario['conta']} e seu cartão {usuario['cartao']} estão ativos.
Conte sempre com a nossa equipe!
"""

resultados = []

for user in usuarios:
    resultados.append({
        "nome": user["nome"],
        "mensagem": gerar_mensagem(user)
    })

# =====================
# 3. LOAD (L)
# =====================

df = pd.DataFrame(resultados)
df.to_csv("mensagens_geradas.csv", index=False)

print("✅ Arquivo gerado com sucesso: mensagens_geradas.csv")
