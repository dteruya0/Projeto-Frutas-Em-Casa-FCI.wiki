# Entrega N1: Projeto de Software - Frutas em Casa

Esta página documenta a fase de análise e prototipagem do sistema de assinatura de feira semanal, conforme os requisitos da disciplina.

---

## 1. Storyboard (Protótipo de Telas)
Abaixo está a sequência de navegação do **Fluxo Principal (Caminho Feliz)**, detalhando desde a autenticação do assinante até a geração do protocolo de sucesso.

> *Link para o protótipo interativo:*(https://www.figma.com/deck/g1OD5SPhtO909kyYRwmgW6)
<img width="1794" height="152" alt="Captura de tela de 2026-03-19 10-25-33" src="https://github.com/user-attachments/assets/d25f7da1-f05f-4328-a6a0-d8f5bc0e9e21" />

### Sequência de Telas:
1. **Autenticação:** Informação do celular e validação via SMS.
2. **Seleção de Plano:** Escolha entre os planos Básico, Premium ou Pro.
3. **Montagem da Cesta (Frutas):** Escolha dos itens conforme limite do plano.
4. **Montagem da Cesta (Legumes):** Escolha dos itens conforme limite do plano.
5. **Montagem da Cesta (Verduras):** Escolha dos itens conforme limite do plano.
6. **Revisão e Endereço:** Confirmação da cesta e dados de entrega.
7. **Pagamento:** Inserção dos dados do cartão de crédito.
8. **Confirmação:** Exibição do sucesso e número de protocolo gerado.

---

## 2. Lista de Classes Candidatas
Para a modelagem do domínio, identificamos as seguintes entidades principais:

| Classe | Atributos |Responsabilidade |
| :--- | :--- | :--- |
| **Assinante** | Celular e Endereço | Identificar o cliente no sistema e define o local de entrega. |
| **PlanoAssinatura** | Nome(Básico, Premium, Pro) e Número de itens | Define as regras e limites de escolha de produtos. |
| **Produto** | Nome, Tipo(verdura, Legume ou Fruta) e Unidade de medida | Representa os itens (Fruta, Legume, Verdura) e suas unidades. |
| **CestaSemanal** | Status(Aguardando/Aprovado) | Status da compra. |
| **Pagamento** | Dados do cartão, Valor total, Número do Protocolo e Status| Valida a transação com a operadora e gera o protocolo. |

---

## 3. Vídeo Explicativo e Responsabilidades
LINK: https://youtu.be/V3n1DqnzTbE

---

## 4. Diagrama de Classes
<img width="1082" height="644" alt="image" src="https://github.com/user-attachments/assets/5707af44-d16d-427e-832e-20b79df9708d" />




## 5. Diagrama de Sequência
<img width="1118" height="746" alt="image" src="https://github.com/user-attachments/assets/727e5d94-755a-4993-aebc-0746742d22e8" />



