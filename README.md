# Playlist de trechos do YouTube — Svelte

Aplicação Svelte que permite salvar trechos específicos de vídeos do YouTube e reproduzi-los em sequência.

## Recursos

- URL normal, URL curta, Shorts, embed ou ID do vídeo
- Início e fim em `mm:ss`, `hh:mm:ss` ou segundos
- Reprodução automática do próximo trecho
- Reordenação, edição e exclusão
- Persistência no `localStorage`
- Sem banco de dados e sem chave de API

## Executar

```bash
npm install
npm run dev
```

Abra o endereço exibido pelo Vite.

## Observações

Os vídeos precisam permitir incorporação. A reprodução automática inicial pode ser limitada pelo navegador até que o usuário clique em um botão, devido às políticas de autoplay.
