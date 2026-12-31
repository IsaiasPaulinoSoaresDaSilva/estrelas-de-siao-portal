# Portal Estrelas de Sião

Landing page estática do Clube de Desbravadores Estrelas de Sião, com conteúdo em português, espanhol e inglês. Não há banco de dados nem dependências externas.

## Executar localmente

Na pasta do projeto, execute:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Acesse http://localhost:8000. Para interromper, pressione `Ctrl+C` no terminal.

A página reúne a história oficial, diretoria e unidades fundadoras, galeria e Campori 2027. A animação de estrelas usa Canvas e respeita a preferência do sistema por movimento reduzido. O seletor de idioma usa JavaScript; sem JavaScript, o conteúdo permanece em português.

Antes de publicar, revisar as traduções, os dados históricos e as autorizações para uso de fotografias e nomes, especialmente de menores. A publicação no Vercel está reservada para depois da validação local.
