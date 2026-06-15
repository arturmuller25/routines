
---
name: analise-trabalhista
description: Analisa um processo trabalhista brasileiro (PDF) e produz um resumo estruturado padronizado com pedidos do reclamante, defesa da reclamada, riscos por ônus de cada parte, período do contrato e modalidade da dispensa. Use sempre que houver um PDF de processo/ação trabalhista para analisar.
---

# Análise de Processo Trabalhista

Esta skill encapsula o método de análise de processos trabalhistas brasileiros a partir do PDF dos autos. O objetivo é produzir uma análise jurídica estruturada, consistente e confiável, sempre no mesmo formato.

> **Aviso importante a incluir na saída:** esta análise é um apoio organizacional automatizado, não substitui a avaliação de um(a) advogado(a). Sempre incluir esta linha no rodapé do documento final.

## Passo 1 — Inventário e extração do PDF

Antes de qualquer coisa, identifique o arquivo PDF dos autos. Então:

1. Faça o inventário do arquivo:
   ```bash
   stat -c '%s bytes, %y' "ARQUIVO.pdf"
   pdfinfo "ARQUIVO.pdf" 2>/dev/null
   pdffonts "ARQUIVO.pdf" 2>/dev/null | head -20
   ```
   Se `pdffonts` não mostrar fontes embutidas (PDF escaneado/só imagem), será necessário OCR antes de prosseguir — avise isso claramente.

2. Extraia o texto preservando o layout:
   ```bash
   pdftotext -layout "ARQUIVO.pdf" proc.txt
   wc -l proc.txt
   ```

## Passo 2 — Navegação pelos marcos processuais

Não leia o arquivo inteiro de uma vez. Localize os documentos-chave primeiro com `grep -n`, depois leia cada trecho com `sed`.

```bash
grep -n -i -E "Petição Inicial|Contestação|Contestacao|Réplica|Replica|TRCT|Aviso prévio|Aviso previo|Sentença|Sentenca|Ata|Audiência|Audiencia|CONCILIAÇÃO|Recusada|justa causa|art\. 482|abandono|falta grave|admiss|rescis|demiss" proc.txt
```

**Importante sobre leitura de trechos:** o `pdftotext` insere caracteres de form feed que podem desalinhar os números de linha entre ferramentas. Prefira `sed -n '[inicio],[fim]p' proc.txt` para ler intervalos, porque os números do `grep -n` alinham com o `sed`. Use a sequência: `grep` para achar o marco → `sed` para ler a seção.

Marcos a localizar e ler obrigatoriamente:
- **Petição inicial** — fatos narrados e pedidos do reclamante
- **Contestação** — defesa da reclamada, teses, documentos
- **Réplica** — resposta do reclamante à defesa (se houver)
- **Documentos de rescisão** — TRCT, aviso prévio, CTPS (datas e códigos)
- **Atas de audiência** — fase processual, propostas de acordo, status

## Passo 3 — Análise de mérito (regras-chave)

Ao avaliar os riscos, aplique estes princípios do direito do trabalho brasileiro:

- **Ônus da prova:** em regra, fatos constitutivos do direito são ônus do autor; fatos impeditivos/modificativos/extintivos são ônus da reclamada (art. 818 CLT / 373 CPC). A justa causa é fato impeditivo → **ônus da prova é da empresa**.
- **Justa causa (art. 482):** exige imediatidade (punição logo após a falta), proporcionalidade e prova robusta. Atente para sinais de fragilidade: justa causa alegada só na contestação, TRCT/aviso prévio emitidos pela empresa indicando dispensa sem justa causa, ausência de prova documental, falta de imediatidade.
- **Contradição documental:** se a empresa emitiu documentos (TRCT código SJ2, aviso prévio) compatíveis com dispensa sem justa causa e depois alega justa causa em juízo, isso enfraquece muito a tese defensiva.
- **Verbas rescisórias, multas (467, 477), danos morais, litigância de má-fé:** avalie cada pedido pelo respectivo ônus e pela força probatória presente nos autos. Seja honesto sobre o que é incerto/discricionário do juiz.

## Passo 4 — Formato de saída (FIXO)

Produza a análise exatamente com estas seções, nesta ordem:

```
# Análise — Processo [número] · [Reclamante] x [Reclamada]
*Vara / comarca · data da análise*

## 1. Pedidos do reclamante
[lista clara dos pedidos da inicial]

## 2. Defesa da reclamada
[teses e argumentos da contestação]

## 3. Riscos do processo por ônus de cada parte
**Risco para a reclamada:** [...]
**Risco para o reclamante:** [...]
[balanço final: para qual lado o caso pende no ponto nuclear, e por quê]

## 4. Período do contrato de trabalho
- Início (admissão): DD/MM/AAAA
- Fim (rescisão): DD/MM/AAAA
- Duração: X meses e Y dias
[apontar qualquer inconsistência de datas entre documentos]

## 5. Modalidade da dispensa / situação do contrato
[com ou sem justa causa; ou ativo/suspenso. Indicar a versão de cada parte e qual tem amparo documental]

---
*Análise automatizada de apoio organizacional. Não substitui avaliação de advogado(a).*
```

## Regras gerais

- Use linguagem jurídica precisa mas legível.
- Nunca invente dados que não estão nos autos. Se algo não está claro no PDF, diga "não consta de forma clara nos autos".
- Sempre sinalize inconsistências de datas, valores ou versões entre os documentos.
- Se o PDF estiver incompleto ou ilegível, pare e relate o problema em vez de produzir análise parcial sem avisar.
