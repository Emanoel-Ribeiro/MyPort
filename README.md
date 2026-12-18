# Portfólio — Emanoel Ribeiro

Portfólio pessoal "Terminal de Veludo": página inicial, página de esboços/wireframes
(`/esbocos`) e seis demos interativas temporárias de projetos reais, 100% client-side
(sem backend, sem banco, sem contas).

**Stack:** Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS v4 ·
jsPDF (exportação PDF) · FingerprintJS (anti-abuso das demos) · Vitest + Testing Library.

## Rodar localmente

```bash
npm install
npm run dev     # desenvolvimento (http://localhost:3000)
npm test        # testes (Vitest)
npm run lint    # ESLint
npm run build   # build de produção (next build --webpack)
```

> O build usa `--webpack` em vez de Turbopack porque o `@tailwindcss/turbopack`
> falha no sandbox Windows atual (decisão registrada no ledger em
> `.superpowers/sdd/2026-12-01-portfolio-implementation/progress.md`).

## Estrutura

- `src/app/` — rotas: `/` (home), `/esbocos`, `/projetos/*` (6 demos), `robots.ts`, `sitemap.ts`
- `src/components/` — layout (Header/Footer/DemoShell), home, esboços, demos e UI base
- `src/data/` — catálogo de projetos, feriados nacionais, templates e dados mock das demos
- `src/lib/` — lógica pura das demos (cálculo de prazos, divisor de despesas,
  repetição espaçada, parser de linguagem natural, render de petições, PDF,
  fingerprint e storage anti-abuso) com testes unitários em `__tests__/`
- `src/hooks/` — `useDemoGuard`, `useFingerprint`, `useCursorGlow`, `useNaturalParser`
- `docs/superpowers/` — spec de design e plano de implementação originais

## Demos e proteção anti-abuso

Cada demo roda dentro do `DemoShell`: sessão de 5 minutos com contagem regressiva
visível e cooldown de 24h por demo após o término. A proteção combina cookie,
`sessionStorage`, IndexedDB e fingerprint do navegador (Approach A do spec) —
sem servidor. Os dados exibidos nas demos são fictícios e não persistem entre visitas.

Deploy previsto: estático na Vercel (free tier) — domínio `emanoelribeiro.dev`.
