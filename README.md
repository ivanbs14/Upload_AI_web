# Upload AI — Frontend

**AI-powered video content generation | React · TypeScript · Vite**

Projeto de estudo desenvolvido durante uma formação da Rocketseat. Interface para processamento de vídeos e geração de títulos, hashtags e resumos utilizando uma API integrada à OpenAI.

[Vídeo de demonstração](https://www.linkedin.com/posts/ivanbarbosa2_rocketseat-rocketseat-reactjs-activity-7115362398164688896-jAYR?utm_source=share&utm_medium=member_desktop) · [Backend](https://github.com/ivanbs14/Upload_AI_API)

![Interface do Upload AI](./capa/01.png)
![Tela do projeto](./capa/02.png)

## Tecnologias

React 18 · TypeScript · Vite · Tailwind CSS 3 · FFmpeg WebAssembly · Axios · AI SDK

## Arquitetura

```text
Vídeo → interface React / FFmpeg → API Fastify → OpenAI
```

## Execução local

```bash
git clone https://github.com/ivanbs14/Upload_AI_web.git
cd Upload_AI_web
pnpm install
pnpm dev
```

Acesse http://localhost:5173. Configure e execute também o backend para utilizar os recursos de IA.

## Scripts

- `pnpm dev`: desenvolvimento.
- `pnpm build`: build.
- `pnpm lint`: análise estática.
- `pnpm preview`: prévia do build.

Projeto educacional de 2023; a execução pode exigir ajustes de compatibilidade com os serviços externos atuais.

## Author

[Ivan Barbosa — Full Stack Software Engineer](https://github.com/ivanbs14) · [LinkedIn](https://www.linkedin.com/in/ivanbarbosa2/)
