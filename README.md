# ORN

Protótipo de moda criado no **Startup Weekend Goiânia Diversidades 2025**. A ideia é ajudar quem está escolhendo uma roupa a comparar a peça com suas preferências e com o que já tem no armário.

[**Abrir a demonstração**](https://tavaresgmg.github.io/orn/) · [Apresentação do evento](PITCH.md) · [Publicação](DEPLOY.md)

<p>
  <img width="32%" src="docs/images/onboarding.png" alt="Criação de perfil com campos para altura, idade e medidas opcionais">
  <img width="32%" src="docs/images/analyze.png" alt="Tela para fotografar uma peça ou escolhê-la na galeria">
  <img width="32%" src="docs/images/kibbe-guide.png" alt="Guia de estilos com exemplos de categorias do método Kibbe">
</p>

## Como explorar

Selecione **Já tenho conta** para navegar pelo catálogo e pelo closet de demonstração. Para conhecer a criação do perfil, use **Começar agora**.

O projeto está inativo e preserva a experiência apresentada no evento. A [análise de peças](src/pages/Analyze.tsx) simula as recomendações no navegador. As pontuações variam aleatoriamente e não representam uma avaliação real da foto.

## Execução local

Requer Node.js 20 e npm. A interface usa React, TypeScript, Tailwind CSS e Framer Motion.

```sh
git clone https://github.com/tavaresgmg/orn.git
cd orn
npm ci
npm run dev
```

Abra o endereço exibido pelo Vite. Para conferir a versão de produção, execute `npm run build` e depois `npm run preview`.

## Guia do código

- [Rotas](src/App.tsx) ligam a apresentação, o perfil, a busca e o closet.
- [Telas](src/pages/) reúnem os fluxos do protótipo.
- [Componentes](src/components/) incluem a navegação inferior compartilhada.

## Licença

MIT.
