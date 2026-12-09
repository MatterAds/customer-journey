# AGENTS.md — customer-journey

Guia para qualquer agente (Claude, Codex, Gemini, Grok) e pessoa que trabalhe neste repositório.

<!-- matter-standard:begin hash=4c8a0ff9b3d5 -->
## Padrão da Matter

Gerado de `standard/` em MatterAds/.github; não edite aqui, abra PR lá. O resto deste arquivo nunca contradiz este bloco. Padrão completo: [ENGINEERING.md](https://github.com/MatterAds/.github/blob/main/standard/ENGINEERING.md).

- **Fluxo:** uma issue do Linear (MatterAds, MAT) = uma branch (`feature/mat-123`) = um PR. Antes do PR, atualize a branch com a `main`, rode o check e só abra com ele verde e o trabalho completo.
- **Check e deploy:** o check são os passos de build e teste do CI (`.github/workflows`): rode-os localmente antes do PR. O deploy é o workflow do push na `main`, então o merge publica. Onde este arquivo descreve outro check ou deploy (app de loja, por exemplo), vale o que ele diz.
- **Approval:** "Needs approval" na issue obriga, "Skip approval" dispensa; sem label, vale o documento "Preferências de agente: <nome>" no Linear, e se ele não fala deste repositório nem do projeto, pede Approval. Com Approval, o PR sai em rascunho e a issue vai para Approval com "Precisa de você"; sem, o PR sai pronto e o Claude Review revisa e faz o merge.
- **Verificação:** rode o check e, em interface ou API, a mudança funcionando. Antes do PR, revise em contexto novo (`/code-review` ou um subagente que não viu a implementação), no máximo 3 rodadas.
- **Docs:** README (Funcionalidades) e `docs/ARQUITETURA.md` (diagramas Mermaid) mudam no mesmo PR que o comportamento. O PR diz "Docs: atualizados" ou "Docs: n/a, porque ...".
- **Dúvida:** decida pela regra deste arquivo e registre a suposição na issue; se não der, comente a pergunta, marque "Precisa de você" e pare.
- **Segurança:** nunca use, imprima ou grave credenciais de produção; não rode deploy, migração nem comando que altere produção; não copie dados reais de leads, clientes ou páginas para testes, logs, issues ou PRs.
<!-- matter-standard:end -->
