# Publicação do ORN

A [demonstração no GitHub Pages](https://tavaresgmg.github.io/orn/) usa o diretório `/orn/`. O nome do caminho diferencia maiúsculas e minúsculas. As rotas internas usam o fragmento da URL, como em `/orn/#/home`, para que a página possa ser recarregada sem uma regra no servidor.

## Conferência local

```sh
npm ci
npm run build
npm run preview
```

Abra o endereço mostrado no terminal com o caminho `/orn/`. Confira a marca e abra **Já tenho conta**. Recarregue a página inicial e teste a navegação até o closet.

## Atualização da demo

O [workflow do GitHub Pages](.github/workflows/deploy.yml) gera e publica `dist/` a cada envio para `main`. A base pública está em [vite.config.ts](vite.config.ts). O script [fix-paths.js](scripts/fix-paths.js) ajusta os ícones e o manifesto após o build.
