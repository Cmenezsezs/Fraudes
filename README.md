# Teste Qui-Quadrado em Análise de Fraude

Este repositório contém um estudo acadêmico sobre **detecção de fraudes em dados financeiros** utilizando a **Lei de Newcomb-Benford** em conjunto com o **Teste Qui-Quadrado**, aplicado aos **dados de desembolsos do BNDES no ano de 2020**, com foco na região Nordeste.

O trabalho foi desenvolvido no contexto da disciplina **Princípios e Técnicas da Análise Estatística Experimental**, do **Programa de Pós-Graduação em Ciência da Computação (PPGCC)** da **Universidade Federal de Pernambuco (UFPE)**.

---

## 📚 Contexto Acadêmico

- **Instituição:** Universidade Federal de Pernambuco – Centro de Informática  
- **Disciplina:** Princípios e Técnicas da Análise Estatística Experimental  
- **Período:** 2021.2  
- **Ano:** 2022  
- **Professora:** Renata Maria Cardoso Rodrigues De Souza  

### 👨‍🎓 Autores
- Clemerson Oliveira da Silva Menezes  
- Ícaro Josias Ferreira Paiva  
- Ítalo Alves Carneiro  
- Luiz Felipe de Barros Jordão Costa  

---

## 🎯 Objetivos

### Objetivo Geral
Analisar de forma eficiente as planilhas orçamentárias do BNDES para identificar possíveis indícios de fraude na saída de capital.

### Objetivo Específico
Verificar, por meio do **Teste Qui-Quadrado**, se os dados de desembolsos do BNDES no ano de 2020 **aderem à Lei de Newcomb-Benford**.

---

## 🧠 Fundamentação Teórica

O trabalho se baseia em três pilares principais:

- **Análise de Fraudes:** conceitos, riscos e técnicas estatísticas aplicadas à auditoria.
- **Lei de Newcomb-Benford:** estudo da distribuição esperada dos dígitos significativos em dados gerados naturalmente.
- **Teste Qui-Quadrado:** teste estatístico de aderência para comparar frequências observadas e esperadas.

São explorados:
- Teste do primeiro dígito  
- Teste do segundo dígito  
- Teste dos dois primeiros dígitos  

---

## 📊 Base de Dados

- **Fonte:** Sistema BNDES – Desembolsos Mensais (2020)
- **Total de registros:** 111.579
- **Principais variáveis analisadas:**
  - Ano
  - Região
  - Setor do BNDES
  - Valor do Desembolso

Os dados não possuem valores ausentes e apresentam forte assimetria, característica compatível com a aplicação da Lei de Benford.

---

## ⚙️ Metodologia

- Linguagem utilizada: **Python**
- Ambiente: **Google Colab**
- Dados filtrados para desembolsos **maiores que R$ 1.000,00**
- Análises realizadas separadamente por setor do BNDES:
  - Comércio e Serviços
  - Indústria
  - Agropecuária
  - Infraestrutura

Para cada setor foram aplicados:
- Lei de Benford (1º dígito, 2º dígito e dois primeiros dígitos)
- Teste Qui-Quadrado com nível de significância de 5%

---

## 📈 Resultados

Os resultados indicam que, para todos os setores analisados na **região Nordeste**, **não houve evidências estatísticas suficientes para rejeitar a hipótese nula**, ou seja:

> Os dados analisados **aderem à Lei de Newcomb-Benford**, não indicando fortes indícios de fraude segundo os testes aplicados.

É importante ressaltar que:
- A aderência à Lei de Benford **não comprova ausência de fraude**
- Desvios servem como **indicadores para investigações mais aprofundadas**

---

## 🔗 Código e Reprodutibilidade

O código utilizado para a análise está disponível no Google Colab:

👉 https://colab.research.google.com/drive/18jcp1bZQ8LDiIVPsG2aRQ88CtsF981Y2

---

## 📌 Observações Importantes

- A Lei de Benford não se aplica a dados artificiais, identificadores ou valores com limites fixos.
- O método deve ser utilizado como **ferramenta auxiliar** em auditorias e análises de fraude.
- Os resultados dependem da qualidade, volume e natureza dos dados.

---

## 📖 Referências

Principais autores e trabalhos utilizados:
- Benford, F. (1938)
- Nigrini, M. (2000, 2012)
- Durtschi, Hillison & Pacini (2004)
- Cunha (2013)

A lista completa de referências encontra-se no relatório do projeto.

---

## 🏷️ Palavras-chave

`Lei de Benford` · `Teste Qui-Quadrado` · `Análise de Fraudes` · `Auditoria Estatística` · `BNDES` · `Python` · `Ciência de Dados`
