# varredura-de-gargalos

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Raciocínio e decisão**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Dá zoom out numa operação e devolve hipóteses de gargalo, não um plano, varrendo cinco grupos: mercado e público, arquitetura de receita, gente e gestão, planejamento tributário e visão sistêmica de quem dirige, cada suspeita com o grau de evidência (medida, relatada, inferida, ausente).

**Quando usar.** Use para "onde está o gargalo", "o que está travando o negócio", "a operação não cresce", "faço tudo e nada anda", "faz um diagnóstico do negócio", "mapeia os problemas", "a empresa está estagnada".

**Quando não usar.** NÃO use para priorizar as hipóteses (`triagem-de-restricao`), refazer a conta de canal e margem (`arquitetura-de-receita`), executar a correção nem auditar um site (`seo-audit` ou auditoria técnica de site).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Conte como a operação funciona hoje (receita, equipe, canais, números que existem).
2. A skill varre cinco grupos: mercado e público, arquitetura de receita, gente e gestão, tributário e visão de quem dirige.
3. Receba hipóteses com grau de evidência, nunca um plano.
4. Leve as hipóteses para a triagem de restrição.

## Exemplo

**Pedido ao agente:**

> Minha empresa de software de gestão para oficinas, no Chile, está estagnada há um ano. Faz o diagnóstico.

**O que você recebe:**

Doze hipóteses distribuídas pelos cinco grupos, cada uma com sinal observado e grau de evidência (medida, relatada, inferida, ausente); destaque para duas inferidas sobre dependência de um único canal e de uma pessoa no comercial; nenhuma recomendação de ação.

## O que vem no repositório

```
SKILL.md
references/
  interface.md
  mapa-dos-5-grupos.md
```

## Configuração

## Contexto do projeto

Esta skill é método puro: não depende de dado do seu negócio e não pede arquivo de contexto.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-varredura-de-gargalos
cd skill-varredura-de-gargalos
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `varredura-de-gargalos` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`arquitetura-de-receita`](https://github.com/clubmartech/skill-arquitetura-de-receita)
- [`dados-e-metricas`](https://github.com/clubmartech/skill-dados-e-metricas)
- [`exigencia-de-evidencia`](https://github.com/clubmartech/skill-exigencia-de-evidencia)
- [`operacoes-marketing`](https://github.com/clubmartech/skill-operacoes-marketing)
- [`pensamento-critico`](https://github.com/clubmartech/skill-pensamento-critico)
- [`reavaliacao-da-restricao`](https://github.com/clubmartech/skill-reavaliacao-da-restricao)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`simulacao-de-consequencia`](https://github.com/clubmartech/skill-simulacao-de-consequencia)
- [`sintese-de-pesquisa`](https://github.com/clubmartech/skill-sintese-de-pesquisa)
- [`triagem-de-restricao`](https://github.com/clubmartech/skill-triagem-de-restricao)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
