# Doctoralia: como ler

Domínio: `https://www.doctoralia.com.br`. Tudo abaixo foi observado em uso real e pode mudar. Se algo falhar, inspecione a página (`read_page` ou `find`) antes de insistir.

## Achar os perfis

Listagem da especialidade na cidade, paginada:

```
/<especialidade>/<cidade>?page=1
/<especialidade>/<cidade>?page=2
...
```

Cada página lista ~20 médicos, com nome, nº de opiniões e link `/perfil/<slug>`. Percorra até acabar (cidades grandes chegam a mais de 10 páginas). Procure o nome de cada médico do guia nos links.

Atalho útil: `/<especialidade>/<cidade>/<convenio>` lista quem aceita o convênio, mas só os que o médico cadastrou.

**Não adivinhe o slug do perfil.** `/perfil/<nome>` inexistente devolve status 200 com uma página genérica (de outra cidade ou especialidade). Confirme que o título da página tem o nome do médico antes de usar os dados. Slugs com sufixo `-2` existem.

## Dados do perfil

No texto da página (`get_page_text`) aparecem: "Número de registro: CRM … RQE …", nota "N de 5 estrelas", "N opiniões", "Experiência em", "Principais doenças tratadas", "Planos de saúde aceitos" e "Planos de saúde não aceitos / só aceita pacientes particulares". A nota e a contagem também estão no JSON-LD (`"ratingValue"`, `"reviewCount"`).

O endereço do perfil pode ser de outra cidade. **Confira.** "Teleconsulta" aparece como um endereço.

## Filtrar comentários por palavra

O campo da página tem placeholder "Escreva a palavra que deseja" (`data-test-id="opinions-search"`). Digitar e apertar Enter muda a URL para:

```
/perfil/<slug>?filter%5Bquery%5D=<palavra>#profile-reviews
```

Então dá para pedir essa URL direto, sem digitar. Cada resposta traz, na primeira página, até ~10 comentários.

Extração de comentários de uma resposta (rode na página do Doctoralia, que é da mesma origem):

```js
window.__run = async (slug, kw) => {
  const r = await fetch('/perfil/' + slug + '?filter%5Bquery%5D=' + encodeURIComponent(kw));
  if (!r.ok) return { err: r.status };
  const d = new DOMParser().parseFromString(await r.text(), 'text/html');
  const blocks = [...d.querySelectorAll('[data-test-id="opinion-block"]')];
  return {
    more: !!d.querySelector('[data-id="load-more-opinions"]'), // há mais que a 1ª página
    n: blocks.length,
    items: blocks.map(b => {
      b.querySelectorAll('.modal,script,style,svg,button').forEach(e => e.remove());
      return b.textContent.replace(/\s+/g, ' ').trim()
        .replace(/Consulta verificada|Opinião Verificada/, '|').slice(0, 330);
    })
  };
};
```

Pontos:

- O texto do comentário **não** está no elemento `opinion-comment` de forma estável. Remova os modais (`.modal`) e leia o texto do bloco inteiro.
- O bloco não traz a nota (estrelas) de cada comentário. Não invente nota por comentário.
- `more: true` significa que há mais comentários além dos lidos. Reporte como "10+".
- Sem palavra no filtro (`''`), vem a primeira página dos comentários mais recentes.

## Interpretar

- Quase todos os médicos têm nota 5. O que diferencia é o **conteúdo** dos comentários.
- Comentário "Consulta verificada" veio de consulta agendada ou número confirmado. Tem mais peso que opinião solta.
- Compare com o Google: se o Doctoralia mostra 5,0 e o Google uma nota bem menor, desconfie do Doctoralia.

## Limites

- Lotes longos: rode em segundo plano e consulte depois. Chamadas que passam de ~45 s no navegador dão timeout.
- Se uma página pedir login ou bloquear, avise. Não tente contornar.
