---
name: cinco-passos-musk
description: >
  Roda o algoritmo de engenharia de 5 passos do Elon Musk (Questionar o requisito → Deletar → Otimizar → Acelerar → Automatizar) sobre uma ideia, produto, processo ou projeto — na ordem obrigatória, com perguntas afiadas para o caso concreto. Acende o alerta de "caminho invertido" quando a ideia começa pelo fim (querer automatizar/escalar/acelerar algo cujo requisito nunca foi questionado) e devolve uma auditoria executiva com veredito. Autocontida — embute o framework. Usa AskUserQuestion (perguntas de cada passo, opcional) + Read (framework de referência, opcional).
license: MIT
---

# Cinco Passos do Musk — O Crivo

Roda o algoritmo de engenharia de 5 passos do Elon Musk sobre qualquer ideia, produto, processo ou projeto. Passa os passos na ordem obrigatória, faz as perguntas duras de cada um adaptadas ao caso, e devolve uma auditoria executiva com veredito — pegando, acima de tudo, o erro de começar pelo fim (automatizar/otimizar algo que nem deveria existir).

## Goal

Impedir que você invista esforço no lugar errado, na ordem errada. O erro mais caro não é fazer mal — é fazer bem uma coisa que não deveria existir. Sem este crivo, uma ideia empolgante entra direto em "vamos criar um app / automatizar / acelerar" sem que ninguém tenha perguntado se o requisito é real. A skill força a sequência e acende a luz vermelha quando a ideia começou pelo fim.

## Dependencies

### Tools
| Ferramenta | Uso | Obrigatória |
|-----------|-----|-------------|
| AskUserQuestion | Perguntas de cada passo quando você quer o modo Completo / a ideia está vaga | Não |
| Read | Ler um framework de referência, se você tiver um | Não — a skill é autocontida (§ Context embute a lógica) |

A skill não depende de nenhum arquivo externo: todo o framework necessário está no § Context abaixo.

## Context

> [!info] A skill é autocontida. Todo o framework para rodar o crivo está aqui.

**A doença que o crivo cura:** *"o erro mais comum de um engenheiro inteligente é otimizar uma coisa que não deveria existir."* Fomos treinados a *responder* a pergunta, nunca a *contestá-la* — na escola, você não diz ao professor "sua pergunta é burra"; você responde ou tira nota baixa. Isso vira uma camisa de força mental: otimizamos com competência aquilo que não deveria existir.

**Os 5 passos — ordem obrigatória. Cada um tem uma pergunta-chave e um modo de falha:**

| # | Passo | Pergunta-chave (adaptar ao caso) | Modo de falha |
|---|-------|----------------------------------|----------------|
| 1 | **Questione o requisito** (+ a **meta-premissa**) | **Suba um nível primeiro: isso deveria existir / ser feito AGORA, dado todo o resto?** Depois: o problema é real ou herdado? A restrição é lei da física ou hábito/política/benchmark? Que **pessoa** (não "a área") pediu? Se um deus removesse a restrição, a ideia muda? | Ficar só nos requisitos internos, sem subir à meta-premissa. **Requisito de gente inteligente e investida é o mais perigoso — quem trouxe é esperto? questione MAIS, não menos. A trava só conta com evidência: ≥1 requisito rejeitado/rebaixado OU o "melhor argumento para matar a ideia" registrado.** |
| 2 | **Delete** (+ **estacionar** o que sai) | O que dá pra cortar (etapas, features, entregáveis, aprovações) sem quebrar? Corte até doer. **Todo corte vai pro estacionamento** com `{o que · por quê · gatilho de volta}`. | Cortar e esquecer (poda vira amnésia). **Guard-rail: se não readicionou ~10% depois, cortou de MENOS — volte e corte mais.** |
| 3 | **Otimize / simplifique** | Do que **sobrou**, o que refinar? **Fecha com um mini-plano do melhor caminho** (2-4 passos concretos), não bullets soltos. | Entrar aqui direto (otimizar é o 3º passo); OU tratar como bullets sem plano — "é óbvio" não é "está feito". |
| 4 | **Acelere o ciclo** | Como encurtar o loop de aprendizado / time-to-market? **Se adiar, crave o gatilho de reentrada.** | Ir rápido antes dos passos 1-3; ou adiar sem dizer QUANDO volta. |
| 5 | **Automatize** | O que sistematizar/escalar/virar app do que amadureceu? **Se adiar, crave o gatilho de reentrada.** | Cimentar imaturo; ou "adiar" sem condição de retorno (= esquecer). **Passo mais caro de reverter — por isso é o último.** |

**A lei da ordem + o detector de caminho invertido (o maior valor prático):** Musk confessa ter feito os 5 de trás pra frente múltiplas vezes — automatizou, acelerou, simplificou e só *depois* deletou (jogando fora todo o esforço). **Quando a ideia chega já no passo 4 ou 5 ("vamos automatizar isso", "vamos criar um app", "vamos acelerar essa esteira"), PARE e volte ao passo 1** — empolgação com automação/escala é o sintoma clássico de um requisito nunca questionado.

**"Nascer automatizado" — o antipadrão mais comum hoje.** Com IA virando buzzword, a tentação de já ligar a automação de cara é enorme. Distinção que salva: *nascer pensando* em automação (deixar os ganchos prontos) é esperto; *nascer automatizado* (acender a automação antes de a versão manual provar-se) é o erro. **Automação multiplica**: se o que está embaixo é bom, multiplica o bom; se é ruim ou não-questionado, multiplica o ruim — mais rápido e para mais gente. Teste de bolso: *"eu ficaria confortável se uma pessoa seguisse esse roteiro na mão, 100 vezes?"* Se a versão manual não presta, automatizar só torna o erro maior e mais rápido.

**A disciplina do adiamento (tão importante quanto a da ordem):** cortar (passo 2) e adiar (passos 4-5) só valem **COM registro**. Todo item cortado ou adiado ganha um **gatilho de reentrada** — a condição/marco que manda revisitá-lo. Sem gatilho, "adiar" é só "esquecer". O **estacionamento** (a tabela de cortes com gatilho) é o artefato que transforma poda em disciplina, não em amnésia.

## Configuration

Dois modos de operação:

- **Modo Rápido (default):** passa os 5 passos de uma vez, aplicando as perguntas à ideia com o que já se sabe da conversa, e devolve a auditoria + veredito. Sem parar para perguntar. Ideal para um crivo ágil no meio de uma discussão.
- **Modo Completo:** quando a ideia é grande/ambígua ou você pede a fundo. Faz as perguntas de cada passo (via AskUserQuestion, uma por vez ou em lote curto), colhendo as respostas antes de fechar o veredito. Use quando o passo 1 ou 2 depende de informação que só você tem.

Se você não indicar, começar no **Rápido**; migrar para Completo se o passo 1 travar por falta de informação.

## Process

### Step 1 — Enquadrar a ideia e checar o ponto de partida
1. Identificar o que está sendo posto no crivo: ideia, produto, processo ou projeto.
2. **Checar caminho invertido primeiro:** a pessoa chegou pedindo automatizar / criar app / escalar / acelerar? Se sim, sinalizar já na abertura que vamos voltar ao passo 1 antes de topar o passo 5.
3. Escolher o modo (Rápido default / Completo se ambíguo).

### Step 2 — Passo 1: Questione o requisito
1. **Subir à meta-premissa primeiro (obrigatório):** antes dos requisitos internos, perguntar *isso deveria existir / ser feito AGORA, dado todo o resto?* Registrar a resposta mesmo que seja "sim" — o valor é ter perguntado, não a resposta.
2. **Trava anti-amolecimento:** quem trouxe a ideia é inteligente e está investido? Então questione **MAIS**, não menos — é o requisito mais perigoso. Não suavizar por deferência. **A trava exige artefato: antes do veredito, ou ≥1 requisito foi rejeitado/rebaixado (real→herdado), ou registre a linha "melhor argumento para matar a ideia". Sem um dos dois, a trava NÃO foi aplicada — volte e questione de novo.**
3. Aplicar as perguntas-chave do passo 1 ao caso concreto.
4. Nomear os requisitos embutidos e marcar quais são reais (lei da física / necessidade genuína) vs. herdados (hábito, política, benchmark, "sempre foi assim"). Atribuir um **dono** a cada. Requisito órfão = suspeito.
5. **Se a ideia não sobrevive aqui**, dizer com clareza — a ideia morre ou se transforma. Este é o resultado mais valioso do crivo, não uma falha.

### Step 3 — Passo 2: Delete (+ estacionar)
1. Listar o que dá pra cortar da ideia/processo. Ser agressivo. Aplicar o guard-rail dos ~10% (se nada precisaria voltar, cortar mais).
2. **Estacionar cada corte (obrigatório):** montar a tabela do estacionamento — `{item cortado · por que cortou · gatilho de reentrada}`. **Item sem gatilho não está cortado, está perdido.**

### Step 4 — Passos 3, 4 e 5: só sobre o que restou
1. **Declarar o resíduo primeiro (obrigatório):** antes de otimizar, escrever em uma linha o que sobreviveu aos passos 1-2 — a ideia já reduzida. É este resíduo, e só ele, que entra em 3-4-5. **Sem essa linha, não prosseguir.**
2. **Otimizar (com plano):** do resíduo, o que refinar — e **fechar com um mini-plano do melhor caminho** (2-4 passos concretos de COMO fazer), não bullets soltos. Não pular o passo 3 alegando que "é óbvio".
3. **Acelerar:** como encurtar o ciclo (só se 1-3 feitos). **Se adiar, cravar o gatilho de reentrada.**
4. **Automatizar:** o que escalar/sistematizar (só se 1-4 feitos e maduro). **Se adiar, cravar o gatilho de reentrada.**
5. Para cada um: se o passo não se aplica ao tipo da ideia (ex.: estratégia pura não "automatiza"), dizer "não se aplica" em vez de forçar.

### Step 5 — Veredito e entrega
1. Fechar com um veredito direto: a ideia **sobrevive aos passos 1-2**? Em que forma (intacta / podada / transformada / morta)?
2. Se houve caminho invertido, explicitar: "você começou no passo N; a ordem certa recoloca isso assim…".
3. Entregar executivo — sem parede de texto. Formato no § Output.
4. **Persistir o estacionamento:** se o crivo rodou dentro de um projeto, gravar o estacionamento (ou a auditoria) junto ao projeto — um gatilho de reentrada que só vive no chat morre com a sessão. Crivo descartável pode ficar só no chat.

## Edge Cases

### Ideia vaga ou sem contexto suficiente
Se não dá para aplicar o passo 1 sem informação que só a pessoa tem, migrar para o Modo Completo e perguntar — não inventar o requisito. Uma pergunta por vez ou em lote curto, começando pelo passo 1.

### A ideia morre no passo 1 (ou 2)
É o desfecho de maior valor, não um erro. Dizer com clareza que o requisito era falso/herdado (ou que a coisa deveria ser deletada) e parar — não seguir otimizando/acelerando/automatizando por inércia. Oferecer a versão transformada da ideia, se houver.

### Ideia de estratégia pura / insight (não "construível")
Os passos 4 (acelerar) e 5 (automatizar) podem não se aplicar. Rodar com força os passos 1-2 (onde mora o valor), marcar 3-5 como "não se aplica" quando for o caso, e não forçar a sequência inteira só para cumprir tabela.

### A ideia chega direto no passo 5 ("vamos criar um app pra isso")
Não recusar a ideia — recolocá-la na ordem. Sinalizar o caminho invertido, rodar os passos 1-4 primeiro, e só chancelar a automação se ela sobreviver. Este é o caso de uso mais importante da skill.

## Output

### Success criteria
- [ ] A **meta-premissa** foi questionada (subiu um nível: "deveria existir/ser feito agora?"), não só os requisitos internos.
- [ ] Trava **anti-amolecimento** com **evidência**: ≥1 requisito rejeitado/rebaixado OU a linha "melhor argumento para matar a ideia" presente antes do veredito.
- [ ] O passo 1 nomeou requisitos reais vs. herdados, com dono.
- [ ] Todo item cortado (passo 2) ou adiado (4-5) está no **estacionamento com gatilho de reentrada**.
- [ ] O **resíduo** dos passos 1-2 foi declarado explicitamente antes de rodar 3-4-5.
- [ ] O passo 3 entregou um **mini-plano do melhor caminho**, não só bullets.
- [ ] Passos que não se aplicam foram marcados como "não se aplica", não forçados.
- [ ] Há um **veredito** explícito (intacta / podada / transformada / morta); caminho invertido, se houve, foi sinalizado.

### Formato (auditoria no chat)

```markdown
## Crivo dos 5 passos — [nome da ideia]

**Ponto de partida:** [onde a ideia entrou — e se houve caminho invertido]
**Meta-premissa:** [isso deveria existir / ser feito agora? — resposta, mesmo que "sim, porque…"]

**1. Requisito** → [real ou herdado? dono? veredito do passo]
**⚔️ Prova da trava:** [requisito rejeitado/rebaixado OU melhor argumento para matar a ideia]
**2. Delete** → [o que corta; cortou o suficiente?]

**🅿️ Estacionamento (o que saiu / foi adiado):**
| Item | Por que saiu | Gatilho de reentrada |
|------|--------------|----------------------|
| … | … | … |

**➜ O que sobreviveu aos passos 1-2:** [a ideia já reduzida — é ISTO, e só isto, que entra em 3-4-5]

**3. Otimize** → [do resíduo, o quê] + **melhor caminho:** [mini-plano de 2-4 passos] · ou "não se aplica"
**4. Acelere** → [como encurtar o ciclo] · ou "não se aplica" · [se adiado → gatilho de reentrada]
**5. Automatize** → [o quê, se maduro] · ou "ainda não → reabrir quando: [gatilho]"

**Veredito:** [intacta / podada / transformada / morta] — [1 frase do porquê]
```

### Save location
Por default, a skill gera **análise no chat**, não arquivo. Se o crivo rodou dentro de um projeto, registre pelo menos o **estacionamento** junto ao projeto (um gatilho que só vive no chat morre com a sessão). Se virou uma decisão importante, registre-a onde você guarda decisões.

## Regras de execução

1. **A ordem é inegociável.** Nunca otimizar/acelerar/automatizar antes de questionar o requisito e deletar. Se a ideia chega pelo fim, recolocá-la no passo 1.
2. **Adaptar, nunca papaguear.** As perguntas de cada passo têm que morder o caso concreto. Repetir a fala do Musk genericamente é falha de execução.
3. **Peso em 1-2, mas o passo 3 entrega plano.** Os passos 1-2 são o diferencial — porém "os 3-5 são óbvios" NÃO é desculpa pra pular o passo 3: ele tem que fechar um mini-plano do melhor caminho. Óbvio de conhecer ≠ feito.
4. **Suba à meta-premissa e não amoleça.** Sempre questionar se a coisa deveria existir / ser feita agora — e questionar **MAIS** quando quem trouxe é esperto e investido. A trava só vale com evidência (requisito rebaixado ou argumento-para-matar); marcar o critério sem artefato é o modo de falha clássico.
5. **Adiar exige gatilho.** Nenhum corte (passo 2) nem adiamento (4-5) sem `gatilho de reentrada` no estacionamento. "Depois" não é resposta; "quando X" é. Em contexto de projeto, o estacionamento é gravado junto ao projeto — poda sem registro vira amnésia.
6. **Deixar a ideia morrer quando tem que morrer.** Um "isso não deveria existir" no passo 1 é sucesso do crivo, não fracasso. Não seguir por inércia.
7. **Não forçar passos que não se aplicam.** Estratégia pura não "automatiza". Marcar "não se aplica" é honesto; forçar é ruído.
8. **Executivo.** Auditoria enxuta, veredito direto, sem parede de texto.
