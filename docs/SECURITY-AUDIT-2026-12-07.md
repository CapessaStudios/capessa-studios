# Auditoria estática — Capessa Studios

Data: 2026-12-07  
Branch: `improvements/safe-audit-2026`

## Estado seguro

- A auditoria e as alterações deste relatório estão nesta branch.
- `main` não foi alterada.
- As regras do Firebase ainda não foram aplicadas no Console.
- Não foi feito merge nem publicação.

## Alterações já presentes nesta branch

- Regras do Realtime Database restringem a escrita administrativa ao UID configurado; a criação de avaliações públicas continua sujeita a validações.
- O painel `admin.html` só apresenta a área administrativa à conta com o UID autorizado.
- `js/search.js` foi reforçado: URLs recebidos do Firebase são limitados a HTTP/HTTPS; cor e classes de ícones são validadas; valores inseridos em atributos HTML são escapados. A pesquisa tenta agora os ficheiros estáticos em `data/` quando o Firebase falha ou não devolve itens, e valida `tags` como array.
- `admin.html`: lista e ações principais do modal usam listeners, evitando interpolar IDs remotos em handlers inline; cor e badge também têm validação/escape.

## Achados que ainda exigem correção/revisão

### Alto — atributos inline no painel administrativo

**Correção parcial aplicada nesta branch:** a lista administrativa usa agora `data-action` / `data-id` e listeners com `addEventListener`; os IDs do Firebase deixaram de ser interpolados em comandos `onclick`. As ações do modal (guardar/fechar) também passaram a listeners e atributos de dados. A cor dos itens é limitada a valores hexadecimais e o estado do badge é escapado.

**Ainda requer revisão:** existem outros templates e controlos do painel que geram HTML dinamicamente. A revisão de 07/12 migrou as ações das avaliações para `data-*` + listeners e removeu o `onerror` inline do cartão de membro. Permanecem handlers inline nos formulários de upload/preview, redes sociais, links e configurações; a migração desses componentes e os testes no browser continuam pendentes.

### Alto — outros handlers inline ainda por rever

A revisão encontrou handlers inline adicionais nos formulários de equipa, avaliações e linhas de redes sociais. Alguns interpolam IDs/nomes de registos remotos em argumentos JavaScript. A correção aplicada a `renderList` e ao modal principal não cobre ainda esses componentes. Devem ser migrados para `dataset` + `addEventListener` e testados antes de considerar a branch pronta para merge.

### Equipa — ações migradas, upload ainda pendente

Os botões de editar/apagar membros e o fluxo de abrir/fechar/guardar o formulário de membro usam listeners e atributos `data-*`. A imagem do membro passou a usar um listener `error` em vez de `onerror` inline. O botão de upload e a pré-visualização da fotografia ainda usam handlers inline e precisam de migração/teste.

### Avaliações — ações sem IDs em JavaScript inline

As ações de responder, remover resposta e apagar avaliação passaram a usar `data-pid`/`data-rid` e listeners. O listener confirma que o registo ainda existe em `reviewsRaw` antes de executar a ação.

### Médio — avaliações públicas e spam

A criação de avaliações continua pública por desenho. As regras validam campos e tamanho, mas não fornecem rate limiting robusto. Para produção, considerar uma função/serviço confiável com limitação de frequência e proteção anti-spam.

### Médio — contador de downloads

O limite de uma contagem por projeto a cada 24 horas usa `localStorage`, que pode ser apagado ou manipulado. Não deve ser tratado como prevenção de fraude. A regra de incremento também não impede completamente automação de pedidos.

### Médio — conteúdo e consistência

- `data/apps.json` contém o item de exemplo “Em Breve”.
- `data/lab.json` contém o item “Experimentos em breve”.
- `data/news.json` contém notícias com datas de 2024; confirmar se continuam relevantes.
- `index.html` tem valores de fallback para estatísticas; confirmar que não apresentam números desatualizados quando o Firebase falha.

## Plano de testes antes de publicar

1. Validar sintaxe JSON de `firebase-rules.json` e dos ficheiros em `data/`.
2. Verificar sintaxe JavaScript de todos os scripts.
3. Testar em browser: navegação desktop/mobile, pesquisa, filtros, páginas e links.
4. Testar painel: login do UID autorizado, rejeição de outra conta, CRUD de cada coleção e respostas às avaliações.
5. Testar regras num Firebase Emulator ou projeto de teste: leituras públicas, escrita negada a utilizadores não administradores, escrita permitida ao administrador e criação/validação de avaliações.
6. Testar falhas de rede e fallback dos dados locais.
7. Só depois rever o diff completo e pedir autorização explícita antes de merge/publicação.

## Limites

Esta é uma revisão estática parcial. Foram validados por parsing JSON `firebase-rules.json` e os ficheiros `data/games.json`, `data/apps.json`, `data/news.json`, `data/tools.json` e `data/lab.json`. Ainda não foram executados testes num browser, Firebase Emulator ou projeto Firebase real. Permanecem handlers inline no painel e não se deve considerar a branch pronta para publicação. A segurança efetiva depende de aplicar e validar as regras no Firebase; a verificação de UID no frontend, sozinha, não protege a base de dados.
