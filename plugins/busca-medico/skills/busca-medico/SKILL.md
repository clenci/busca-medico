---
name: busca-medico
description: >-
  Pesquisa e ranqueia médicos de um convênio ou plano de saúde numa cidade e
  especialidade, cruzando o guia médico com avaliações do Doctoralia e do Google.
  Use quando o usuário quiser escolher, comparar ou indicar médicos por
  avaliação, ou descobrir quais os mais indicados para marcar consulta dentro do
  plano de saúde. Devolve ranking, riscos de cada médico e roteiro de ligação.
---

# busca-medico

Ajuda o usuário a escolher médico dentro do convênio dele, com base em avaliações públicas. Responda sempre em português do Brasil.

Esta skill **não agenda, não envia mensagens e não paga nada**. Ela só pesquisa, compara e recomenda. O usuário liga e marca.

## Antes de começar: perguntar o que falta (uma única vez)

Reúna em uma só pergunta o que ainda não foi dito:

1. **Guia do convênio:** o link da lista de resultados, ou convênio + cidade + especialidade.
2. **Motivo da consulta, em palavras-chave** (termos de especialidade ou de condição, curtos). **Nunca coloque nome, diagnóstico detalhado ou dados pessoais do usuário em buscas na web.**
3. **Palavras para filtrar comentários.** Sugira: as do motivo + "agenda" + o nome do convênio. Se o caso envolver um tratamento ou medicamento muito comentado, sugira também o nome dele.
4. **Preferências:** bairro, aceita teleconsulta, restrições de horário.

## Navegador

Prefira o navegador que o usuário indicar. Sem indicação, use o navegador embutido e, se ele estiver bloqueado ou sem permissão, peça ao usuário para liberar ou ofereça usar o Claude in Chrome. Não tente contornar bloqueios, captchas nem permissões. Feche as abas que você abriu ao terminar.

## Fluxo

### Fase 1 — Lista base (guia do convênio)

Abra o guia e extraia o texto da página. Para cada médico guarde: nome, CRM, endereços, telefones, "Provável Disponibilidade", se há "Agende on-line". **Descarte** quem tem a marca "Não faz mais parte da rede credenciada". Registre quantos entraram e quantos saíram.

### Fase 2 — Doctoralia

Leia `reference/doctoralia.md`. Resumo:

- Ache o perfil de cada médico **pela listagem** da cidade (`/<especialidade>/<cidade>?page=N`), não adivinhando o endereço do perfil. Endereço adivinhado redireciona para uma página genérica de outra cidade.
- Colete nota, nº de opiniões, convênios aceitos, endereços e CRM/RQE.
- Aplique o filtro por palavra (`?filter[query]=palavra`) e leia os comentários.
- Número de opiniões mede **popularidade**, não qualidade. Quase todos têm nota 5; não ranqueie só por isso.

### Fase 3 — Google

Leia `reference/google.md`. Resumo:

- A nota do Google costuma ser **mais baixa e mais informativa** que a do Doctoralia. É comum o médico ter 5,0 no Doctoralia e uma nota bem menor no Google.
- Consulte com **pausa de 9 a 13 segundos** entre buscas. Sem pausa, o Google bloqueia com erro 429 depois de ~30 consultas. Se bloquear, **pare** e avise. Não contorne.
- **Só aceite a nota** se o nome e o endereço da ficha batem com o médico. Se a ficha for de clínica, diga "ficha da clínica". Se não achar, escreva "sem nota confirmada". **Nunca estime nota.**
- O **texto** das avaliações do Google não é acessível de forma confiável. Para os finalistas, peça que o usuário cole as avaliações (veja "Pedir avaliações coladas").

### Fase 4 — Cruzamento de consistência

Antes de ranquear, procure e sinalize, para cada médico:

- **Convênio:** o Doctoralia diz que só atende particular, ou o guia lista e o comentário diz "não atende o plano" / "não aceita novos pacientes do convênio".
- **Local:** endereço do Google ou do Doctoralia em outra cidade (já aconteceu: ficha em uma cidade diferente da listada no guia).
- **Nota:** diferença grande entre Doctoralia e Google.
- **Ficha de clínica:** a nota mistura vários profissionais.
- **Número igual em duas fichas:** provável erro de captura. Descarte.

### Fase 5 — Análise dos comentários

Só analise comentários **completos**. Se o texto estiver cortado ("… Mais"), diga que está cortado e peça o texto inteiro. Conclusão sobre texto truncado já levou a erro de avaliação.

Para cada finalista:

- Separe **queixa de acesso** (telefone, agenda, recepção, remarcação) de **queixa clínica** (pressa, desrespeito, estigma, foco em remédio).
- Pese por **recência** e **curtidas**. Queixa de 5 anos pesa menos que a de 6 meses.
- Leia as **respostas do médico**: tom defensivo ou explicativo, e se confirma o fato relatado.
- Avise sobre **avaliações em rajada** (muitas no mesmo mês, contas com poucas avaliações) e sobre **amostra pequena**.
- Diga o que **não aparece**: "nada sobre o motivo da consulta", "ninguém cita o convênio".
- Calcule o que o texto sustenta contra a nota. Se a nota é menor que o texto sugere, é porque há avaliações baixas sem texto.

### Fase 6 — Relatório

Use `templates/relatorio.md`. Entregue:

1. Tabela de ranking: Google, Doctoralia, a favor, riscos, telefone e vaga do guia.
2. Resumo curto por médico, com **nível de confiança** (alto, médio, baixo) e por quê.
3. Quem evitar e o motivo.
4. Roteiro de ligação.
5. Limitações: o que não foi possível verificar.

Encerre com uma única decisão para o usuário (por exemplo, "quer que eu analise os próximos da lista?").

## Pedir avaliações coladas

Quando precisar do texto do Google, explique em 3 linhas: abra a ficha do médico no Google, clique em "avaliações", role até o fim e cole **tudo**, sem cortar o texto, com as estrelas se possível. Peça um médico por vez. Ao receber, conte quantas têm texto e quantas não, e some as queixas por tipo.

## Regras que valem sempre

- Cite a fonte de cada número (Guia, Doctoralia, Google).
- Não repita nome, e-mail ou dado de saúde do usuário em buscas ou URLs.
- Avaliação não substitui checar o **CRM e o RQE** no conselho regional de medicina do estado do médico.
- Não classifique ninguém como "bom" ou "ruim" como médico. Diga o que os relatos de pacientes sugerem e o grau de confiança.
- Relatos são de pacientes e não foram verificados. Diga isso.
- Não diga que um médico atende o convênio sem fonte. Quem decide é a ligação.
- A pergunta-chave de toda ligação: **"Vocês estão aceitando novos pacientes pelo [convênio]? Para qual data? Em qual endereço?"**

## Técnicas que evitam retrabalho

- A saída da ferramenta de JavaScript do navegador é cortada perto de 900 caracteres. Rode lotes **dentro da página**, guarde em uma variável (`window.__x`) e imprima só resumos curtos.
- Lotes longos (dezenas de consultas) rodam **em segundo plano** (promessa guardada em `window`), com pausas. Consulte o andamento depois.
- Não devolva URLs com dados de consulta na saída. O navegador bloqueia a resposta.
- Prefira várias chamadas independentes em paralelo quando não dependem uma da outra.
