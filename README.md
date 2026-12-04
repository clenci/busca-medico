# busca-medico

Plugin do Claude Code com uma skill que **escolhe médicos dentro do seu convênio com base em avaliações públicas**.

Você informa o convênio, a cidade, a especialidade e o motivo da consulta. A skill lê o guia médico do convênio, cruza com as avaliações do **Doctoralia** e do **Google**, aponta inconsistências e devolve um **ranking com riscos** e um **roteiro de ligação**.

> Esta skill só pesquisa e recomenda. Ela **não agenda consulta, não envia mensagens e não paga nada**. Quem liga e marca é você. Não é indicação médica.

## Para que serve

Guias de convênio listam dezenas de médicos sem nenhuma avaliação. Plataformas de avaliação têm notas, mas quase todos aparecem com 5 estrelas. O que decide a escolha está nos comentários, na nota do Google e nas divergências entre as fontes. A skill faz esse trabalho:

- descarta quem **saiu da rede** do convênio;
- lê os comentários do Doctoralia **filtrados por palavras** que importam para o seu caso (ex.: o motivo da consulta, "agenda", o nome do convênio);
- consulta a **nota do Google**, conferindo se a ficha é mesmo do médico;
- cruza as fontes e sinaliza **conflitos** (ex.: médico que consta no guia mas atende só particular, ficha do Google em outra cidade, nota muito diferente entre as duas fontes);
- analisa as avaliações por tema, separando queixa de **acesso** (telefone, agenda) de queixa **clínica** (pressa, desrespeito), pesando recência e respostas do médico;
- entrega o ranking e o que **não foi possível verificar**.

## Como a skill funciona

| Fase | O que acontece |
|---|---|
| 0. Perguntas | Pergunta, de uma vez só: link do guia (ou convênio + cidade + especialidade), motivo da consulta em palavras-chave, palavras para filtrar comentários e preferências. |
| 1. Guia do convênio | Extrai nome, CRM, endereço, telefone, disponibilidade e agenda on-line. Descarta quem saiu da rede. |
| 2. Doctoralia | Acha cada perfil pela listagem da cidade, lê nota, convênios e endereços, e filtra os comentários por palavra. |
| 3. Google | Lê a nota e a quantidade de avaliações, com pausa entre consultas. Só aceita a ficha se nome e endereço batem. Para os finalistas, pede que você **cole** as avaliações completas. |
| 4. Cruzamento | Procura inconsistências de convênio, local, nota e tipo de ficha. |
| 5. Análise | Lê os comentários por tema, com recência, curtidas, respostas do médico e sinais de avaliações em rajada. |
| 6. Relatório | Tabela de ranking, resumo por médico com nível de confiança, quem evitar, roteiro de ligação e limitações. |

### Regras que a skill segue

- **Nunca estima** nota. Se não achou ou não casou a ficha, escreve "sem nota confirmada".
- **Não conclui com texto cortado.** Se o comentário termina em "… Mais", pede o texto inteiro.
- **Para no primeiro bloqueio** do Google (erro 429) e avisa. Não contorna captcha nem bloqueios.
- **Não envia dados pessoais ou de saúde** do usuário em buscas. Só especialidade e cidade.
- Lembra que avaliação não substitui checar **CRM e RQE** no conselho regional.
- Termina com uma pergunta-chave para a ligação: *"Vocês estão aceitando novos pacientes pelo convênio? Para qual data?"*

## Instalação

Pré-requisito: [Claude Code](https://claude.com/claude-code) instalado, e um navegador acessível ao Claude (o navegador embutido do app ou a extensão **Claude in Chrome**).

Este repositório é um **marketplace de plugins** com um plugin dentro. A instalação tem dois passos: adicionar o marketplace e instalar o plugin.

### 1. Adicione o marketplace

Dentro do Claude Code:

```text
/plugin marketplace add clenci/busca-medico
```

Ou, pelo terminal:

```powershell
claude plugin marketplace add clenci/busca-medico
```

### 2. Instale o plugin

```text
/plugin install busca-medico@busca-medico
```

### Instalar só em um projeto local

Por padrão o plugin é instalado para o seu usuário. Para instalar **somente no projeto em que você está** (fica registrado em `.claude/settings.json` daquele projeto e vale para quem trabalha nele), rode dentro da pasta do projeto:

```powershell
claude plugin install busca-medico@busca-medico --scope project
```

Se preferir não versionar a instalação, use `--scope local` (fica só na sua máquina, para aquele projeto).

### Instalar a partir de uma cópia local do repositório

```powershell
git clone https://github.com/clenci/busca-medico.git
claude plugin marketplace add .\busca-medico
claude plugin install busca-medico@busca-medico --scope project
```

### Testar sem instalar

```powershell
claude --plugin-dir .\busca-medico\plugins\busca-medico
```

Depois de instalar, reinicie a sessão do Claude Code (ou use `/reload-plugins`, se disponível) para a skill aparecer.

## Como usar

Peça em linguagem natural. Exemplos:

> Preciso de `<especialidade>` no `<convênio>` em `<cidade>` para `<motivo da consulta>`. Busque as avaliações e me diga quais tentar primeiro. Guia: `<link da lista de resultados>`

> Compare os médicos desta lista do meu plano e me diga quem evitar: `<link ou lista de nomes>`.

Também dá para chamar a skill pelo nome: `/busca-medico:busca-medico`.

A skill vai pedir o que faltar. Para os finalistas, ela pedirá que você cole as avaliações do Google (abra a ficha do médico no Google, clique em "avaliações", role até o fim e cole tudo, um médico por vez).

## O que esperar na prática

- A coleta de dezenas de médicos leva **vários minutos**, por causa das pausas entre consultas ao Google.
- A cobertura do Google é **parcial**: nem todo médico tem ficha, e algumas fichas são de clínicas. A skill avisa quando isso acontece.
- Os resultados dependem do que as plataformas mostram no dia. Páginas mudam; se algo falhar, a skill avisa em vez de inventar.

## Estrutura do repositório

```text
busca-medico/
├── .claude-plugin/
│   └── marketplace.json            # catálogo: aponta para o plugin
├── plugins/
│   └── busca-medico/
│       ├── .claude-plugin/
│       │   └── plugin.json         # metadados do plugin
│       └── skills/
│           └── busca-medico/
│               ├── SKILL.md        # fluxo e regras da skill
│               ├── reference/
│               │   ├── doctoralia.md   # como achar perfis e filtrar comentários
│               │   └── google.md       # como ler nota, ritmo, conferência da ficha
│               └── templates/
│                   └── relatorio.md    # modelo do relatório final
├── .gitignore
└── README.md
```

## Limitações e cuidados

- São **relatos de pacientes**, não verificados de forma independente.
- Nota e quantidade de avaliações medem **popularidade e experiência de atendimento**, não competência médica.
- Avaliações podem estar desatualizadas, ser enviesadas ou chegar em rajada. A skill sinaliza quando percebe.
- O convênio aceito por um médico muda. **Sempre confirme por telefone** antes de contar com a vaga.
- Confira o registro (**CRM** e **RQE**) no conselho regional de medicina.
- Use por sua conta. Respeite os termos de uso de cada site consultado.

## Contribuindo

Sugestões e correções são bem-vindas por *issue* ou *pull request*. Áreas que mais precisam de ajuda: suporte a mais guias de convênio, outras plataformas de avaliação e mudanças no layout do Doctoralia.

## Licença

[MIT](LICENSE).
