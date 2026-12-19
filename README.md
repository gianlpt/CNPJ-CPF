# Validador e Gerador de CPF e CNPJ

Aplicação web para validar e gerar CPF, CNPJ numérico e CNPJ alfanumérico, desenvolvida com React e Vite.

## Funcionalidades

- Validação dos três tipos de documento em um único campo, com identificação automática do tipo.
- Aceitação de documentos sem máscara ou com a máscara correta, permitindo espaços nas extremidades.
- Geração de documentos com ou sem máscara.
- Cópia do documento gerado para a área de transferência, com confirmação de sucesso e mensagem em caso de falha.
- Interface responsiva para computadores e dispositivos móveis.

A validação confere o formato e os dígitos verificadores. Os documentos gerados não representam necessariamente cadastros reais de pessoas ou empresas.

## Tecnologias

- React
- Vite
- JavaScript
- CSS

## Requisitos

- Node.js 22.22.2+ na linha 22 ou 24.15.0+ na linha 24.
- npm.

## Execução local

Instale as dependências e inicie a aplicação:

```bash
npm ci
npm run dev
```

Acesse o endereço informado pelo Vite no terminal.

## Build de produção

```bash
npm run build
```

Os arquivos de produção são gerados em `dist/`. Para visualizar o build localmente:

```bash
npm run preview
```

## Aplicação online

[Acessar o validador e gerador](https://cnpj-cpf.vercel.app/)
