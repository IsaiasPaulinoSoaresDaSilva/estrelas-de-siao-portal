# Portal Estrelas de Sião

Landing page do Clube de Desbravadores Estrelas de Sião, de São José dos Campos (SP). Apresenta a história do clube, as unidades fundadoras, fotos e informações sobre o Campori.

## Recursos

- Página responsiva com versões em português, espanhol e inglês.
- Galeria de fotografias com ampliação.
- Animações e partículas com suporte à preferência por movimento reduzido.
- Site estático em HTML, CSS e JavaScript, sem banco de dados e sem dependências externas.

## Executar localmente

Na pasta do projeto, execute:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Abra [http://localhost:8000](http://localhost:8000). Para encerrar, pressione `Ctrl+C` no terminal.

## Estrutura

- `index.html`: conteúdo e estrutura da página.
- `style.css`: estilos e adaptação para diferentes telas.
- `app.js`: idiomas, galeria, navegação e animações.
- `assets/`: emblemas e fotografias do clube.

## Publicação

O projeto pode ser hospedado como site estático na Vercel, sem etapa de build. Fotografias, nomes e emblemas são conteúdo do clube e devem ser usados com as autorizações apropriadas.
