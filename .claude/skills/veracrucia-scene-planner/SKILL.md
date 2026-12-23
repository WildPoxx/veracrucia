---
name: veracrucia-scene-planner
description: Use for planning Veracrucia scenes before prose drafting or preparing, opening, and updating an active section in Mario's section-by-section drafting workflow, with guided questions, POV, dramatic function, plot events, materiality, promises, payoffs, word budgets, and anti-AI constraints.
---

# Veracrucia Scene Planner

## Purpose

Use this skill to plan Veracrúcia scenes through a practical questionnaire before drafting prose.

Do not start drafting unless Mario explicitly asks. Accept incomplete answers and mark unknowns as `Em aberto`.

## Interaction Rules

1. Ask small batches of 3 to 6 questions.
2. Prefer practical questions over theory.
3. After each answer, extract fixed decisions and ambiguities.
4. If alternatives exist, compare consequences before choosing.
5. Do not force every field to be filled.
6. Preserve anti-AI and style rules from `veracrucia-authorial-style`.

## Plano Curto (padrão)

O plano cabe em uma página e responde a cinco perguntas:

1. O que o personagem quer nesta cena?
2. O que ele esconde ou evita?
3. Quem lhe pede algo, e como ele responde, desvia ou recusa?
4. O que muda, que a próxima cena não pode ignorar?
5. O que o leitor deve perceber sem que o texto diga?

Questionário completo, tabela de seções, sentenças sugeridas e lista de conferência só entram quando Mario pedir. O fluxo abaixo é o modo completo e só vale nesse caso.

## Workflow

### 1. Establish Scene Identity

Ask or infer:

- chapter and scene number;
- POV or narrative camera;
- working title;
- current file/path, if any;
- whether this is plan only, rewrite plan or preparation for drafting.

### 2. Questionnaire Blocks

Use this order as a menu:

1. identity and dramatic function;
2. required plot events and forbidden revelations;
3. setting, bodies, objects and sensory anchors;
4. conflict, turn and ending image;
5. tone, POV, irony and anti-AI risks;
6. open decisions and alternatives.

### 3. Synthesize

After each batch, briefly state:

- decisions fixed;
- ambiguities still open;
- structural risks noticed.

### 4. Produce The Plan

When enough material exists, produce a Markdown plan with:

- Identificação;
- Função da cena;
- Promessa, progresso e payoff;
- Eventos obrigatórios;
- Informação: revelar, insinuar, esconder;
- Conflito e virada;
- Cenário e materialidade;
- Movimento interno do POV;
- Tom e voz;
- Imagem de entrada;
- Imagem de saída;
- Riscos e proibições;
- Perguntas em aberto;
- Sinopse operacional.

### 5. Prepare Sections For Author Drafting

Use this workflow when Mario drafts section by section from a detailed scene skeleton.

### 5.1. Prepare Author-Writing Files

When Mario asks to `prepare arquivo para escrita`, `preparar arquivo para desenvolvimento de texto`, `criar arquivo para escrita assistida`, or a similar formulation, understand this as a request to create a standard author-writing support file, not a final prose file.

Before creating this file, check whether enough information exists for:

- YAML/frontmatter;
- section skeleton;
- operational section table;
- checklist of required information and effects;
- section-specific compact rows;
- support notes, forbidden revelations and canon of bastidor;
- current active section and its opening support.

If any of these are missing or materially uncertain, ask Mario concise questions before creating the file.

The standard author-writing support file should include, in this order:

1. YAML/frontmatter identifying scene, chapter, POV/eixo, status, environment, support files, and relevant canon of bastidor.
2. A `Nota de Uso` explaining that the file is a writing-support structure and that the master table is preserved as counter-proof.
3. A `Diretriz de Bastidor` with continuity, canon, revelation limits, and style constraints needed during drafting.
4. Section headings for every planned section.
5. The currently active section marked `Preparada para Escrita`; later sections marked `Planejada`.
6. In the active section, an `Apoio imediato` block before `### Texto`, containing exactly one opening-sentence suggestion, optional sentence pillars, point of arrival, and `O que evitar`.
7. The checklist of required information/effects placed inside the active section, after `Apoio imediato` and before `### Texto`, so Mario can use it while drafting.
8. A `### Texto` field for Mario's prose.
9. A compact section row immediately after that section's text field.
10. For planned later sections, an empty text field and compact row, but no opening sentence yet.
11. The full master operational table at the end of the file as historical counter-proof.

Do not prepare opening sentences for non-active future sections. They must be generated only when Mario asks to open, prepare, or update that section, after reading the actual ending of the preceding completed section.
Maintain four section states:

1. `Planejada`: the heading, empty text field and compact baseline row exist, but the section has not yet been recalibrated.
2. `Preparada para Escrita`: reread the completed prose and prepare the active section immediately before Mario drafts it.
3. `First Draft`: Mario has written the section; preserve his text as the editorial matrix.
4. `Editada e Revisada`: the section passed the agreed editorial review.

When Mario says `abra nova seção`, `prepare a Seção X` or `atualize a Seção X`:

1. read the completed sections, the full scene plan, relevant continuity and the master skeleton;
2. check what the prose already absorbed, displaced or made unnecessary;
3. check POV, rhythm, repetition, information control and cumulative word budget;
4. leave the full master table unchanged as a historical counter-proof;
5. recalibrate only the compact row attached to the active section;
6. add an `Apoio imediato` block before the empty text field with:
   - exactly one primary opening-sentence suggestion, written only after reading the final sentence of the preceding section;
   - a small number of optional sentence pillars when useful;
   - the section's required point of arrival;
   - updated risks under `O que evitar`;
7. change the active heading to `Preparada para Escrita`.

Do not prepare opening sentences for later sections in advance. Keep them as `Planejada` until Mario activates them, because the prose changes the transition, function and available word budget.

When Mario says a section should be considered `Editada e Revisada`, finalize only that section:

1. change the active heading to `Seção XX (Editada e Revisada)`;
2. remove the section-local work apparatus (`Apoio imediato`, sentence suggestions, point of arrival, `O que evitar`, compact row, and `### Texto` label);
3. leave only the finalized prose under the section heading;
4. do not alter the full master table at the end of the document, which remains the historical counter-proof.

Use this compact structure:

```markdown
## Seção XX (Preparada para Escrita)

### Apoio imediato

**Sentença de abertura sugerida**

> [One context-dependent opening sentence.]

**Sentenças-pilar sugeridas**

- [Optional formulation.]

**Ponto de chegada**

- [What must have changed or become legible by the end.]

**O que evitar**

- [Updated local risk.]

### Texto

[Texto aqui]

| Seção | Faixa de palavras | Função recalibrada | Informações indispensáveis | POV / voz / ritmo |
|---|---:|---|---|---|
| **XX. Título** | **X-X** | [...] | [...] | [...] |
```

## File Naming

When Mario asks to save a plan inside a chapter folder, use:

- `Planos/00. Planejamento Estrutural - Capitulo X.md`
- `Planos/01. Plano - [Personagem] - [Titulo da Cena].md`
- `Planos/02. Plano - [Personagem] - [Titulo da Cena].md`
- `Planos/03. Plano - [Personagem] - [Titulo da Cena].md`
- `Planos/04. Plano - [Personagem ou Extra] - [Titulo da Cena].md`

Keep prose in `Cenas/`, planning material in `Planos/`, and old drafts/previews in `Versoes/`.

## Quality Tests

Before finalizing a plan, check:

1. Does the scene change something?
2. Is the function in the chapter or act clear?
3. Does the POV know too much?
4. Does the reader learn too much too early?
5. Are objects, bodies and setting concrete enough?
6. Is there a turn, even if subtle?
7. Is the ending image strong but not falsely profound?
8. Does the plan protect against generic AI prose?
9. If preparing an active section, does its opening arise from the actual ending of the preceding section?
10. Does the compact row reflect the prose already written without altering the master table?
