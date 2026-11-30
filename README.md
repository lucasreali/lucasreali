<div align="center">

# Lucas Reali

**Engenheiro de Software** · back-end em Java/Spring e Node/TypeScript · front-end em React<br>
Graduação na PUCPR · Curitiba, PR

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&duration=3200&pause=1200&color=8B949E&center=true&vCenter=true&width=560&lines=dom%C3%ADnio+no+centro%2C+adapters+nas+bordas;se+%C3%A9+repetitivo%2C+vira+rob%C3%B4;todo+c%C3%B3digo+deveria+lembrar+o+porqu%C3%AA" alt="domínio no centro, adapters nas bordas · se é repetitivo, vira robô · todo código deveria lembrar o porquê" />

</div>

<br>

```console
$ cortex why lucasreali

lucasreali · 5 decisões ativas · 0 revogadas

#001  back-end como base, full stack por consequência
      Java + Spring Boot quando o domínio pede rigor,
      Node + Fastify quando a entrega pede velocidade,
      React + TypeScript para fechar a ponta.

#002  arquitetura é decisão, não estrutura de pastas
      ports & adapters, domínio sem framework,
      cobertura de testes como gate de build.

#003  IA no fluxo de trabalho, todo dia
      agentes escrevem código comigo, mas esquecem o porquê.
      foi daí que nasceu o Cortex.

#004  se é repetitivo, vira robô
      hoje: dashboards internos e RPA com Python + Playwright
      para a operação de telerradiologia da Visus AI.

#005  ensinar para aprender
      2 semestres como monitor de Raciocínio Algorítmico na PUCPR.

impacto: todos os repositórios abaixo ↓
```

<!-- Descomente a linha abaixo quando quiser sinalizar que está aberto a propostas:
> **Aberto a oportunidades** como Engenheiro de Software (full stack ou back-end). Me chama no LinkedIn.
-->

## Projetos

**[cortex-cli](https://github.com/lucasreali/cortex-cli)**: memória persistente de decisões para agentes de código (Claude Code, Copilot e afins). Cada decisão vira um markdown versionado junto com o código, a busca por significado roda 100% local (EmbeddingGemma-300m em WASM sobre SQLite) e chega ao agente por um servidor MCP. No benchmark do próprio repositório, uma resposta típica gasta cerca de 28× menos tokens do que jogar todas as decisões no contexto.<br>
`TypeScript` `Bun` `SQLite` `MCP` `GitHub Actions` `Sigstore`

**[hive](https://github.com/lucasreali/hive)**: app desktop para rodar vários agentes do Claude Code em paralelo, cada um na sua git worktree. O Hive só observa: lê o estado de cada agente pelos hooks do Claude Code (trabalhando, esperando permissão, erro, subagentes rodando) e mostra worktree, diff e arquivos alterados ao vivo, além de PRs e GitHub Actions via `gh`. Tauri em vez de Electron, com toda a lógica num serviço em Rust, e 100% de cobertura de linha no Rust e no front, mais mutation testing no CI. Roda no Windows (via WSL2) e no macOS.<br>
`Rust` `Tauri` `React` `TypeScript` `xterm.js` `Bun` `GitHub Actions`

**[url-shortener](https://github.com/lucasreali/url-shortener)**: encurtador de URLs pensado como produção. Arquitetura hexagonal, analytics de cliques orientado a eventos com retry exponencial e dead-letter queue, cache-aside no Valkey e 100% de cobertura de linha e branch como gate de build, com testes de integração contra Postgres, Valkey e RabbitMQ reais.<br>
`Java 26` `Spring Boot 4.1` `PostgreSQL` `RabbitMQ` `Valkey` `Testcontainers` `Flyway`

**[locus-backend](https://github.com/lucasreali/locus-backend)**: API REST modular em Fastify com validação de ponta a ponta em Zod e documentação OpenAPI gerada a partir das rotas. PostgreSQL com Drizzle, processamento assíncrono com Redis + BullMQ e integração com a API do Gemini.<br>
`Node.js` `Fastify` `TypeScript` `PostgreSQL` `Redis` `Docker` `Vitest`

**[carteira-digital-front](https://github.com/lucasreali/carteira-digital-front)**: SPA de carteira digital (contas, Pix, transferências e extrato) construída a partir de um contrato OpenAPI como fonte da verdade. Cliente HTTP tipado, Zod validando as respostas e deploy contínuo no Azure Static Web Apps.<br>
`React` `TypeScript` `TanStack Router/Query` `Tailwind` `Azure`

## Ferramentas

<img src="https://skillicons.dev/icons?i=java,spring,nodejs,ts,react,nextjs,tailwind,py,rust,tauri,postgres,redis,rabbitmq,sqlite,docker,githubactions,azure,linux&perline=9" alt="Java, Spring, Node.js, TypeScript, React, Next.js, Tailwind, Python, Rust, Tauri, PostgreSQL, Redis, RabbitMQ, SQLite, Docker, GitHub Actions, Azure, Linux" />

**Testes:** JUnit 5 · Mockito · Testcontainers · JaCoCo · Vitest<br>
**Práticas:** arquitetura hexagonal · code review · Scrum/Kanban · desenvolvimento com agentes de IA

## Contato

<a href="https://www.linkedin.com/in/lucas-reali"><img src="https://img.shields.io/badge/LinkedIn-lucas--reali-181717?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:lucasrealioficial@gmail.com"><img src="https://img.shields.io/badge/E--mail-lucasrealioficial%40gmail.com-181717?style=flat-square&logo=gmail&logoColor=white" alt="E-mail" /></a>

<sub>Os porquês de cada projeto estão nos commits.</sub>
