# Cinco Passos do Musk — O Crivo

Uma skill para [Claude Code](https://claude.com/claude-code) que passa qualquer ideia, produto, processo ou projeto pelo algoritmo de engenharia de cinco passos do Elon Musk — **na ordem certa** — e te avisa quando você começou pelo fim.

> *"O erro mais comum de um engenheiro inteligente é otimizar uma coisa que não deveria existir."* — Elon Musk

---

## O problema que ela resolve

Existe um jeito silencioso de desperdiçar trabalho: fazer muito bem uma coisa que nem precisava ser feita. Você contrata gente, escreve código, monta processo, roda planilha — tudo com competência — para servir a um requisito que ninguém nunca parou para questionar.

Musk tem uma explicação boa para por que caímos nisso. Na escola, fomos treinados a **responder** a pergunta, não a contestá-la. Você não levanta a mão para dizer ao professor que a pergunta dele é burra; você responde, ou tira nota baixa. Depois de quinze anos disso, a gente sai com uma espécie de camisa de força mental: aceita o enunciado do problema como dado e vai direto executar. O resultado é que ficamos excelentes em otimizar aquilo que simplesmente não deveria existir.

Hoje o problema tem uma versão nova e mais cara. Com IA virando palavra da moda, a tentação é já querer nascer automatizado — ligar um agente, criar um app, escalar de cara. Só que automação multiplica: se o que está embaixo presta, ela multiplica o que presta; se não presta, ela espalha o erro mais rápido e para mais gente. Automatizar cedo demais é o jeito moderno de otimizar o que não deveria existir.

## O que esta skill faz

Ela roda um "crivo": pega a sua ideia e a faz passar pelos cinco passos do Musk, um de cada vez, na ordem obrigatória. Em cada passo ela faz as perguntas duras daquele passo — adaptadas ao seu caso concreto, não no genérico — e no fim te devolve uma auditoria executiva com um veredito: a ideia sobrevive, ou ela morre / se transforma / precisa ser podada?

O maior valor não está em nenhum passo isolado. Está na **ordem** e no que ela impede.

## A ideia central: a ordem é tudo

Os cinco passos são estes:

1. **Questione o requisito.** Isso deveria existir? Quem pediu? A restrição é lei da física ou é só hábito, política interna, "sempre foi assim"?
2. **Delete.** Corte etapas, features, aprovações, campos, relatórios. Corte até doer. Se você nunca precisa readicionar nada do que cortou, é porque cortou de menos.
3. **Otimize.** Só agora, e só o que sobrou dos dois primeiros passos, você refina.
4. **Acelere.** Encurte o ciclo de aprendizado — mas só depois de ter feito os três primeiros.
5. **Automatize.** Sistematize, escale, vire app. Por último, sempre.

O próprio Musk conta que já fez esses cinco passos de trás para frente, várias vezes: automatizou uma coisa, acelerou, otimizou — e só no fim descobriu que aquilo deveria ter sido **deletado** desde o começo. Todo o esforço de automação foi para o lixo. É esse erro que a ordem existe para prevenir.

Repare na lógica por trás da sequência: cada passo é mais caro de desfazer que o anterior. Questionar um requisito custa quase nada (você só muda de ideia). Deletar custa pouco (é só readicionar). Mas automatizar custa caro — você já gastou o esforço de construir, e criou gente e processos que dependem daquilo. Por isso automação vem por último: você só paga o preço mais alto depois que a coisa já provou que merece existir.

## O coração da skill: o detector de caminho invertido

Na prática, o momento em que essa skill mais te salva é este: você chega animado dizendo *"vamos criar um app pra isso"*, *"vamos automatizar essa esteira"*, *"vamos acelerar esse fluxo"*. Empolgação com automação e escala é o sintoma clássico de um requisito que nunca foi questionado.

Quando isso acontece, a skill não recusa a sua ideia. Ela **para, acende a luz vermelha e recoloca a ideia na ordem** — roda os passos 1 a 4 primeiro, e só chancela a automação se ela sobreviver ao crivo.

Um teste de bolso que a skill usa muito: *"eu ficaria confortável se uma pessoa seguisse esse roteiro na mão, cem vezes?"* Se a versão manual ainda não é boa o bastante para um humano rodar, automatizar só vai fazer o erro acontecer mais rápido e maior.

## O que é do Musk e o que estendemos

Por honestidade intelectual, vale separar. O núcleo é todo do Musk: os cinco passos, a ordem obrigatória, o "seus requisitos são definitivamente burros", o perigo do requisito que vem de gente inteligente, o "se você não readiciona coisas de volta, não deletou o suficiente" e a confissão do caminho invertido. Isso vem da fala dele (entrevista ao canal *Everyday Astronaut*; a formulação também aparece na biografia de Walter Isaacson).

Em cima disso, a skill acrescenta algumas travas para uso em decisões de negócio e produto, fiéis ao espírito do original:

- **Meta-premissa** — antes de discutir se o requisito está certo, subir um nível e perguntar se aquilo deveria ser feito *agora*, dado todo o resto que está na mesa.
- **Estacionamento com gatilho de reentrada** — na fábrica do Musk, a linha de produção avisa quando um corte fez falta (você readiciona a peça). Em trabalho de escritório não existe esse aviso: o que você cortou some da memória. Então cada corte é registrado com a condição que manda revisitá-lo. Sem isso, "adiar" é só um sinônimo bonito de "esquecer".
- **Trava anti-amolecimento com evidência** — é fácil marcar "questionei bastante" sem ter questionado nada. A skill exige um artefato: ou pelo menos um requisito foi rebaixado de "real" para "herdado", ou você escreve, com todas as letras, o melhor argumento para matar a própria ideia.
- **Mini-plano no passo 3** — otimizar não pode virar uma lista de bons desejos; o passo fecha com dois a quatro passos concretos de como fazer.

## Como instalar

Esta skill segue o formato de skills do Claude Code (uma pasta com um `SKILL.md`).

```bash
# clone o repositório
git clone https://github.com/pmf-labs/cinco-passos-musk.git

# copie a skill para a pasta de skills do Claude Code
mkdir -p ~/.claude/skills/cinco-passos-musk
cp cinco-passos-musk/SKILL.md ~/.claude/skills/cinco-passos-musk/
```

No Windows, o destino equivalente é `%USERPROFILE%\.claude\skills\cinco-passos-musk\`.

Depois é só reabrir o Claude Code e a skill fica disponível.

## Como usar

Você não precisa decorar comando nenhum. Fale naturalmente que a skill entende:

- *"Passa o crivo nessa ideia."*
- *"Roda os cinco passos do Musk aqui."*
- *"Será que isso devia existir?"*
- *"Me ajuda a pensar isso na ordem certa."*
- *"Acho que a gente devia criar um app pra isso."* ← aqui ela provavelmente vai acender o alerta de caminho invertido sozinha.

Ela trabalha em dois modos. No **Rápido** (o padrão), ela passa os cinco passos de uma vez com o que já sabe da conversa e te entrega o veredito — bom para um crivo ágil no meio de uma discussão. No **Completo**, ela para e te faz as perguntas de cada passo antes de fechar, útil quando a ideia é grande ou depende de informação que só você tem.

### Um exemplo do que sai

```markdown
## Crivo dos 5 passos — automatizar o follow-up de leads no WhatsApp

Ponto de partida: você chegou no passo 5 ("vamos botar uma IA respondendo").
⚠️ Caminho invertido detectado — voltando ao passo 1.

Meta-premissa: esse follow-up deveria existir agora? Sim — há leads esfriando sem resposta.

1. Requisito → o requisito real é "responder rápido", não "responder com IA".
   "Com IA" é herdado da moda, não da necessidade.
⚔️ Prova da trava: requisito "tem que ser IA" rebaixado de real para herdado.

2. Delete → dos 6 modelos de mensagem, 4 são ruído. Sobram 2.

🅿️ Estacionamento
| Item                | Por que saiu               | Gatilho de reentrada          |
|---------------------|----------------------------|-------------------------------|
| IA respondendo      | roteiro nunca validado     | quando a versão manual bater  |
|                     |                            | 80% de resposta em 2 semanas  |

➜ O que sobreviveu: um roteiro curto de 2 mensagens, enviado por uma pessoa.

3. Otimize → melhor caminho: (1) escrever as 2 mensagens; (2) rodar 1 semana na
   mão; (3) medir taxa de resposta; (4) só então decidir o que automatizar.
4. Acelere → responder em até 1h (hoje leva 1 dia).
5. Automatize → ainda não. Reabrir quando o roteiro manual provar que converte.

Veredito: transformada — de "app com IA" para "2 mensagens boas, enviadas na mão,
que talvez virem automação depois".
```

## Estrutura do repositório

```
cinco-passos-musk/
├── README.md     ← este arquivo
├── SKILL.md      ← a skill em si (o que o Claude Code carrega)
└── LICENSE       ← MIT
```

A skill é **autocontida**: todo o framework necessário para rodar o crivo está dentro do próprio `SKILL.md`, na seção `Context`. Você não precisa de nenhum arquivo externo.

## Fonte e créditos

O algoritmo é de **Elon Musk**, apresentado por ele em entrevista ao canal [Everyday Astronaut](https://www.youtube.com/@EverydayAstronaut) e também registrado na biografia *Elon Musk*, de Walter Isaacson (2023). Esta skill é uma releitura aplicada do método a decisões de negócio, produto e processo — não reproduz o material original.

## Licença

[MIT](LICENSE) © 2026 pmf-labs. Use, adapte e compartilhe à vontade.
