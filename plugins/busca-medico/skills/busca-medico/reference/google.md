# Google: nota e avaliações

## O que dá e o que não dá

- **Dá:** a nota e o nº de avaliações da ficha ("painel de conhecimento") do médico, lendo a página de resultados.
- **Não dá (de forma confiável):** o texto das avaliações. Peça que o usuário cole (veja a skill, "Pedir avaliações coladas").

## Consulta

Busca na página `https://www.google.com/search?hl=pt-BR&q=<consulta>`, com consulta do tipo `Dr <nome> <especialidade> <cidade>`. Rode a partir da própria página do Google (mesma origem) com `fetch('/search?...')`.

Na resposta, a nota está num elemento com `aria-label="Avaliação: 4,2 de 5,"` e o texto da ficha tem "N avaliações no Google". No texto, nota e contagem aparecem **coladas**: "4,237 avaliações no Google" é nota 4,2 com 37 avaliações. Separe com a regra: primeiro dígito, vírgula, segundo dígito = nota; o resto = contagem.

```js
window.__q = async (nome, especialidade, cidade) => {
  const r = await fetch('/search?hl=pt-BR&q=' + encodeURIComponent('Dr ' + nome.toLowerCase() + ' ' + especialidade + ' ' + cidade));
  if (r.status !== 200) return { s: r.status };           // 429 = bloqueio, pare
  const t = new DOMParser().parseFromString(await r.text(), 'text/html')
            .body.textContent.replace(/\s+/g, ' ');
  const m = t.match(/(\d),(\d)(\d*)\s*avalia[çc][õo]es no Google/);
  if (!m) return { s: 200, none: true };
  const i = t.indexOf(m[0]);
  return { s: 200, nota: m[1] + ',' + m[2], n: m[3], ctx: t.slice(Math.max(0, i - 70), i + 60) };
};
```

## Ritmo e bloqueio

- Faça **uma consulta a cada 9 a 13 segundos**. Rodando sem pausa, o Google respondeu **HTTP 429** (tela "tráfego incomum") depois de umas 30 consultas.
- Rode em segundo plano (promessa guardada em `window`), com `setTimeout` entre consultas, e consulte o andamento.
- Ao primeiro 429: **pare**, avise o usuário e entregue o que já foi coletado. Não tente contornar, trocar de aparência nem resolver captcha.

## Conferir se a ficha é do médico

Cada nota só vale se a ficha casa. Sempre leia o contexto (`ctx`) e confira:

1. **Nome** da ficha contém o sobrenome e o primeiro nome do médico.
2. **Endereço** bate com o do guia ou do Doctoralia.
3. **Tipo de ficha:** se for "Clínica …", "Policlínica", "Instituto", diga "ficha da clínica" (a nota mistura profissionais).

Casos reais que o cruzamento pegou: ficha de fisioterapia, ficha de instituto, ficha de outro médico com nome parecido, e **contagem de avaliações idêntica em duas fichas de médicos diferentes**, que indicava erro. Nesses casos escreva "sem nota confirmada" e **retire** a nota.

## Texto colado pelo usuário

Quando o usuário colar as avaliações:

1. Confirme a ficha pelo cabeçalho (nome, endereço, nota, total). Se o cabeçalho não veio, diga que confirmou só pelo nome.
2. Conte: com texto, sem texto, elogios, reclamações.
3. Se algum texto termina em "… Mais", ele está cortado. Peça o texto completo antes de concluir.
4. Leia as **respostas do proprietário**: confirmam ou negam o fato? Qual o tom?
5. Compare o que o texto sustenta com a nota. Se a nota é menor que o texto sugere, há avaliações baixas sem texto.
6. Avaliações sem texto e sem estrela visível não entram na análise; só na contagem.
7. Procure sinais de **rajada**: muitas avaliações "há um mês" e respostas do médico todas "há um mês", inclusive a comentários antigos.
