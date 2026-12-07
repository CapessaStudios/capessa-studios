# Capessa Studios — plano de melhorias seguro

## Estado da cópia de trabalho

- Branch de trabalho: `improvements/safe-audit-2026`
- Base: branch `main` no momento da criação
- A branch `main` e o site publicado não foram alterados.
- Publicação: GitHub Pages; alterações nesta branch não devem publicar o site principal.

## Achados confirmados na revisão inicial

### Crítico — autorização de escrita no Firebase

O ficheiro `firebase-rules.json` permite `.write: "auth != null"` nas coleções `games`, `apps`, `news`, `updates`, `settings`, `tools` e `lab`.

O painel `admin.html` considera qualquer sessão Firebase autenticada suficiente para mostrar a interface administrativa. Não foi encontrada, na parte de autenticação revista, uma verificação de função/UID de administrador.

**Não alterar estas regras automaticamente ainda:** é necessário identificar o UID Firebase do administrador legítimo ou definir e implementar um mecanismo seguro de custom claims. Aplicar uma allowlist sem o UID correto pode bloquear o próprio proprietário; manter `auth != null` deixa qualquer conta autenticada com escrita.

### Alto — avaliações públicas

As regras permitem criar avaliações sem autenticação, com validações básicas de campos e limites de tamanho. Não foi identificada proteção contra submissões repetidas/rate limiting nas regras analisadas. A proteção contra spam deve ser feita num serviço confiável, não apenas no browser.

### Médio — contador de downloads

`js/loader.js` usa `localStorage` para limitar a contagem a um registo por projeto por navegador em 24 horas. Isto melhora a experiência normal, mas pode ser contornado e não é uma proteção contra manipulação.

### Conteúdo e consistência

- `data/apps.json` contém um item de exemplo “Em Breve”.
- `data/lab.json` contém um item “Experimentos em breve”.
- `data/news.json` inclui publicações datadas de 2024.
- `index.html` apresenta estatísticas de fallback fixas (por exemplo, downloads) que devem ser verificadas contra os dados reais.
- `README.md` contém apenas uma descrição mínima.

### Qualidade e testes

Não foi encontrado `package.json` nem workflow de deploy/testes nos caminhos padrão revistos. Antes de publicar, adicionar verificações automáticas leves adequadas a um site estático e validar JSON, ligações locais e regras Firebase.

## Plano por etapas

1. Confirmar o mecanismo/UID de administrador Firebase antes de endurecer as regras.
2. Adicionar verificações automatizadas de ficheiros e ligações locais.
3. Corrigir os problemas de conteúdo e consistência, sem inventar estatísticas.
4. Rever formulários, renderização HTML e segurança contra XSS.
5. Testar a versão da branch; só depois abrir Pull Request para revisão.
6. Não fazer merge nem publicar sem aprovação explícita do proprietário.

## Limites desta revisão

Esta é uma revisão estática inicial do código consultado. Ainda não equivale a teste funcional em browser, auditoria completa de todas as páginas, nem validação das regras diretamente no projeto Firebase ativo.
