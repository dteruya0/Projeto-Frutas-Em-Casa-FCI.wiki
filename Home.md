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
| **Plano** | Tipo(Básico, Premium, Pro), maxintems e o preço do plano | Define as regras e limites de escolha de produtos. |
| **Assinatura** | status(ativo, cancelado etc), diaCobrança, plano e dataInicio | Representa os detalhes de uma assinatura específica. |
| **Produto** | Nome, categoria(verdura, Legume ou Fruta), Unidade de medida e preço | Representa os itens (Fruta, Legume, Verdura) e suas unidades. |
| **CestaSemanal** | Status(Aguardando/Aprovado) | Status da compra. |
| **Pagamento** | dataPagamento, valor, id e Status| Valida a transação com a operadora e gera o protocolo. |
| **Protocolo** | numProtocolo, dataEmissao| Protocolo gerado a partir de um pagamento em especifico|


---

## 3. Vídeo Explicativo e Responsabilidades
LINK: https://youtu.be/V3n1DqnzTbE

---

## 4. Diagrama de Classes
<img width="1149" height="680" alt="image" src="https://github.com/user-attachments/assets/36959839-9537-4c74-969f-6bb874badf7c" />

## 5. Diagrama de Sequência
<img width="1050" height="854" alt="image" src="https://github.com/user-attachments/assets/6561e568-50c9-4ca4-972d-e1490316220c" />

Nota: Alguns parâmetros foram simplificados como "dados" para priorizar a clareza visual e evitar a poluição do diagrama; entretanto, tais parametros estão de acordo com as definições do Diagrama de Classes. Além disso, as etapas de escolha de frutas, legumes e verduras que deveriam estar em loop, foram representadas de forma linear, em vez de utilizar estruturas de loop, para reduzir a complexidade do diagrama e facilitar a compreensão do fluxo principal.

## 6. Diagrama de Classe de Projeto
<img width="744" height="720" alt="image" src="https://github.com/user-attachments/assets/00fe553a-ee0c-4f0a-8ccd-55161381ef78" />



