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
- `admin.html`: lista e ações principais do modal usam listeners, evitando interpolar IDs remotos em handlers inline; cor e badge também têm validação/escape. Os previews de screenshots e fotos da equipa aceitam apenas URLs HTTP/HTTPS e escapam atributos; mensagens de erro são apresentadas como texto, não HTML; classes de ícones de links e etiquetas de pesquisa são escapadas.

## Achados que ainda exigem correção/revisão

### Alto — atributos inline no painel administrativo

**Correção parcial aplicada nesta branch:** a lista administrativa usa agora `data-action` / `data-id` e listeners com `addEventListener`; os IDs do Firebase deixaram de ser interpolados em comandos `onclick`. As ações do modal (guardar/fechar) também passaram a listeners e atributos de dados. A cor dos itens é limitada a valores hexadecimais e o estado do badge é escapado.

**Estado após revisão:** os handlers HTML inline (`onclick`, `oninput`, `onchange`, `onerror` e `onsubmit`) foram removidos dos templates revistos em `admin.html`. As ações de avaliações, formulários de item, upload/preview, redes sociais, links, configurações e equipa usam atributos `data-*` e listeners. A sintaxe do script inline foi compilada com sucesso; falta validar o comportamento real no browser.

### Alto — handlers inline removidos, comportamento por testar

Os templates já não contêm handlers HTML inline. Os handlers programáticos usados para upload de ficheiros e eventos de overlay continuam a ser listeners/propriedades JavaScript, não atributos HTML. A revisão também corrigiu a inserção de mensagens de erro e URLs de screenshots/fotos em HTML. É necessário testar no browser se todos os controlos continuam a funcionar, sobretudo uploads, preview de imagens, adição/remoção de redes e links dinâmicos.

### Equipa — ações, preview e upload migrados

Os botões de editar/apagar membros, abrir/fechar/guardar o formulário, preview da fotografia e upload usam listeners e atributos `data-*`. A imagem do membro usa um listener `error` em vez de `onerror` inline. Testar o fluxo completo no browser.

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

1. **Concluído:** validar sintaxe JSON de `firebase-rules.json`, `firebase-import.json`, `manifest.webmanifest` e dos oito ficheiros em `data/` (`apps`, `games`, `lab`, `news`, `settings`, `tools`, `updates` e `games`).
2. **Concluído parcialmente:** compilar sintaxe do script inline de `admin.html` e de `js/search.js`.
3. Testar em browser: navegação desktop/mobile, pesquisa, filtros, páginas e links.
4. Testar painel: login do UID autorizado, rejeição de outra conta, CRUD de cada coleção, upload/preview e respostas às avaliações.
5. Testar regras num Firebase Emulator ou projeto de teste: leituras públicas, escrita negada a utilizadores não administradores, escrita permitida ao administrador e criação/validação de avaliações.
6. Testar falhas de rede e fallback dos dados locais.
7. Só depois rever o diff completo e pedir autorização explícita antes de merge/publicação.

## Limites

Não existe `package.json` nem workflow de GitHub Actions na branch para executar testes automatizados em CI; as verificações de sintaxe foram feitas diretamente no conteúdo recuperado do repositório. Esta é uma revisão estática, não um teste funcional. Foram validados por parsing JSON `firebase-rules.json`, `firebase-import.json`, `manifest.webmanifest` e todos os oito ficheiros JSON em `data/`; a sintaxe JavaScript do script inline de `admin.html` e de `js/search.js` também compilou sem erros. Ainda não foram executados testes num browser, Firebase Emulator ou projeto Firebase real. A branch não está pronta para publicação até esses testes passarem. A segurança efetiva depende de aplicar e validar as regras no Firebase; a verificação de UID no frontend, sozinha, não protege a base de dados.
