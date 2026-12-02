# KROMA 94 · Lab 35mm (PWA)

Laboratório fotográfico 100% nativo no navegador para revelar fotos RAW (`.CR2`, `.CR3`, `.NEF`, `.ARW`, `.DNG`, `.RAF`) e JPEG/PNG com emulsões de filme 35mm, grão otimizado para Instagram, edição por gestos na tela e álbuns analógicos interativos.

## Como publicar no GitHub Pages
1. Extraia o conteúdo deste `.zip` na raiz do seu repositório no GitHub (`index.html`, `manifest.webmanifest`, `sw.js` e pasta `icons/`).
2. No repositório, vá em **Settings → Pages → Build and deployment → Deploy from a branch** (`main` / `/root`).
3. Abra o link `https://<seu-usuario>.github.io/<seu-repo>/` no Chrome (Android ou Desktop) e toque em **Instalar** para usar como aplicativo nativo.

## Persistência em Cache
- **Configurações do usuário** (tema escuro/claro, último filme 35mm, estilo de capa, grão social, borda 35mm, data '94, formato e resolução de exportação) são salvas automaticamente em `localStorage`.
- **Álbuns revelados e fotos soltas da galeria** ficam salvos localmente em `IndexedDB`, permanecendo disponíveis mesmo após fechar o aplicativo.
