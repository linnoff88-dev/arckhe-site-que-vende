# CLAUDE.md — site-que-vende

Kit que mede os 5 padrões do site que vende (auditor Playwright + amostras + skill). Guia em `guia/` (PT, `en/`, `es/`).

- Commits: autor `linnoff88-dev <linnoff88-dev@gmail.com>`. Repo `linnoff88-dev/site-que-vende`, Pages da raiz (branch main).
- Antes de qualquer commit: `bash tests/rodar.sh` → `TUDO OK`. O par `exemplos/ruim` (0 de 5) e `exemplos/bom` (5 de 5) é o teste de aceitaçêo: nêo afrouxar o auditor para um exemplo passar.
- Nêo citar fonte, autor, canal nem curso em nenhum arquivo (regra do Nei, 23/10/2026). Números só os de `skill/arckhe-site-que-vende/referencias/cinco-padroes.md`.
- Mudou o fluxo? Atualizar "O processo, do início ao fim" no README (PT/EN/ES) no mesmo commit.
- Versêo em `VERSION` e `skill/arckhe-site-que-vende/scripts/package.json` (semver do Nei: minor carrega o patch).

## Self-learning

When I correct you, or you catch yourself making a mistake: before continuing, add the lesson as a one-line rule under ## Lessons
- Ao substituir a base do Pages em README/HTML, não incluir barra final no replace (base + '/guia/' gera '//'): checar com grep por '//' antes do commit. (01/12/2026)
- No Windows, linhas de HTML gerado podem terminar com '\r': usar rstrip('\r') antes de regex ancorada com $, senão o replace falha silenciosamente. (01/12/2026), so it never happens again.

## Lessons
- Medir movimento por mudança de posiçêo (getBoundingClientRect) conta imagem carregando como animaçêo em site real: usar só opacidade, transform, recorte e filtro. (09/11/2026)
- Botêo neutro (preto/branco) faz o "matiz parecido" casar com todo o texto da página: contar cor fora do clique só quando o destaque é colorido. (09/11/2026)
