# AGENTS.md — customer-journey

Guia para qualquer agente (Claude, Codex, Gemini, Grok) e pessoa que trabalhe neste repositório.

## Check

Descreva aqui o comando único de check do repositório (formatação, lint e testes).

<!-- matter-standard:begin hash=8814ff5e2ae9 -->
## Padrão da Matter

Gerado de `standard/` em MatterAds/.github; não edite aqui, abra PR lá. O resto deste arquivo nunca contradiz este bloco. Padrão completo: [ENGINEERING.md](https://github.com/MatterAds/.github/blob/main/standard/ENGINEERING.md).

- **Fluxo:** uma issue do Linear (MatterAds, MAT) = uma branch (`feature/mat-123`) = um PR. Antes do PR, atualize a branch com a `main`, rode o check deste arquivo e só abra com ele verde e o trabalho completo.
- **Approval:** este repositório ainda não está em `standard/repos.yml`, então todo PR de agente sai **em rascunho** (Approval com "Precisa de você") até alguém registrar lá se o merge faz deploy; depois o Claude Review revisa e faz o merge.
- **Verificação:** rode o check e, em interface ou API, a mudança funcionando. Antes do PR, revise em contexto novo (`/code-review` ou um subagente que não viu a implementação), no máximo 3 rodadas.
- **Docs:** README (Funcionalidades) e `docs/ARQUITETURA.md` (diagramas Mermaid) mudam no mesmo PR que o comportamento. O PR diz "Docs: atualizados" ou "Docs: n/a, porque ...".
- **Dúvida:** decida pela regra deste arquivo e registre a suposição na issue; se não der, comente a pergunta, marque "Precisa de você" e pare.
- **Segurança:** nunca use, imprima ou grave credenciais de produção; não rode deploy, migração nem comando que altere produção; não copie dados reais de leads, clientes ou páginas para testes, logs, issues ou PRs.
<!-- matter-standard:end -->
