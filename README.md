# Steam · Catálogo de jogos

Aplicação em React e Vite para explorar jogos e abrir suas páginas de detalhes. O código do aplicativo e os arquivos de mídia ficam em `STEAM/`.

[Acessar o catálogo na Vercel](https://steam-silk-two.vercel.app/)

## Executar localmente

Com Node.js e npm instalados, execute a partir da raiz do repositório.

```sh
cd STEAM
npm ci
npm run dev
```

Abra o endereço informado pelo Vite. Para gerar a versão de produção, execute `npm run build` na mesma pasta.

## Estrutura

- `STEAM/src/pages/` contém a página inicial e as páginas de detalhes.
- `STEAM/src/objetos/Jogos.js` define os dados do catálogo.
- `STEAM/src/assets/` reúne imagens e vídeos.
