# OfertaSync Brasil · página institucional

Esta pasta contém exclusivamente a página pública estática do OfertaSync Brasil.

## Publicação no GitHub Pages

1. Crie um repositório público exclusivo para a página institucional.
2. Copie apenas o conteúdo desta pasta para a raiz desse repositório.
3. Mantenha `index.html`, `privacy.html` e `styles.css` na raiz do repositório.
4. Em **Settings → Pages**, escolha **Deploy from a branch**.
5. Selecione a branch principal e a pasta **/(root)**.
6. Salve e aguarde o endereço HTTPS ser disponibilizado.

Não copie para esse repositório o backend, o frontend operacional, a pasta `data/`, arquivos `.env`, tokens, banco SQLite ou qualquer outro arquivo fora de `public_site`.

O endereço esperado do site será `https://SEU_USUARIO.github.io/NOME_DO_REPOSITORIO/`. Ele serve como página institucional, URL pública do projeto e referência para a política de privacidade.

Importante: esse endereço estático não deve ser usado automaticamente como `Redirect URI` do OAuth. O `Redirect URI` precisa ser um endpoint HTTPS do backend capaz de receber o `code` e concluir a troca de token. O backend atual permanece local e privado nas portas já existentes; portanto, a publicação desta pasta não expõe nem substitui o callback operacional.

