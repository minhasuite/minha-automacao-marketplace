# Publicar um pacote no catálogo

1. Crie o seu repositório com o `minha-automacao.json` na raiz, ou numa pasta.
   O formato está em
   [docs/pacotes.md](https://github.com/minhasuite/minha-automacao/blob/master/docs/pacotes.md).
2. Teste na sua casa: **Pacotes › Instalados**, cole a URL e confira a
   prévia. O manifesto precisa passar sem erro, e os blueprints precisam
   gerar automação que publica.
3. Abra um pull request aqui somando uma entrada em `index.json`:

```json
{
  "key": "meu-pacote",
  "name": "Meu pacote",
  "description": "O que ele faz, em uma ou duas frases.",
  "url": "https://github.com/voce/meu-pacote",
  "author": "Seu nome",
  "tags": ["luz", "blueprint"]
}
```

## Regras do catálogo

- `key`: minúsculas, números, `-` e `_`, de 2 a 60 caracteres. É única no
  catálogo e igual à `key` do manifesto.
- `url`: repositório do GitHub (raiz ou `/tree/<ref>/<pasta>`), do GitLab, ou
  a URL https do manifesto.
- **Sem código no servidor.** Pacote que tente contornar isso (script em
  texto, URL que baixa executável) é recusado.
- Card JavaScript (`card`) precisa do `sha256` do arquivo e de uma versão
  fixa. Card que muda sem mudar o hash não instala.
- `official` é só para os pacotes deste repositório (pasta `packages/`).
- Escreva os textos que a pessoa vai ler (nome, descrição, rótulos das
  entradas) no idioma do seu público. Os oficiais são em português.

## Pacote oficial novo

Crie a pasta em `packages/<key>/` com o `minha-automacao.json` e some a
entrada no `index.json`, com `"official": true` e a URL
`https://github.com/minhasuite/minha-automacao-marketplace/tree/main/packages/<key>`.
