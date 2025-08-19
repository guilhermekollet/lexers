## Gramática CSS3Lexer.g4

A gramática utilizada é a `CSS3Lexer.g4`, proveniente do repositório [grammars‑v4](https://github.com/antlr/grammars-v4). As categorias de tokens seguem rigorosamente a especificação [CSS Syntax Level 3](https://www.w3.org/TR/css-syntax-3/), contemplando identificadores, números, strings, URLs, hashes, entre outros.

### Referências

- [GitHub — grammars-v4](https://github.com/antlr/grammars-v4)
- [W3C — CSS Syntax Level 3](https://www.w3.org/TR/css-syntax-3/)
- [Stack Overflow — CSS Comments](https://stackoverflow.com/questions/tagged/css)

---

### Principais Tokens

#### IDENT

Reconhece identificadores CSS, como `color`, `--var`, `grid-template`.  
Segundo a especificação, um identificador pode iniciar opcionalmente com hífen (`-`) e admite escapes Unicode. Após o prefixo, aceita letras, dígitos, hífens, underscore e escapes.  
Referência: [W3C — Identifiers](https://www.w3.org/TR/css-syntax-3/#ident-token-diagram)

#### STRING

Reconhece strings delimitadas por aspas simples ou duplas, incluindo sequências de escape. Suporta “line continuation” (quebra de linha precedida por barra invertida `\`).  
Referência: [W3C — Strings](https://www.w3.org/TR/css-syntax-3/#string-token-diagram)

#### COMMENT

Reconhece comentários no estilo C (`/* ... */`). Por padrão, são enviados para um canal oculto (skip). A regra clássica é não-gulosa, garantindo que o comentário seja encerrado no primeiro `*/`.  
Referência: [Stack Overflow — CSS Comments](https://stackoverflow.com/questions/417142/what-is-the-css-syntax-for-comments)

---

### Observação Estrutural

O lexer CSS é tipicamente monomodal, ou seja, opera em um único modo, pois o significado dos lexemas não depende do contexto de tags. A especificação define explicitamente o conjunto de tokens e seus efeitos, como `PERCENTAGE`, `DIMENSION`, `URL`, entre outros, que aparecem como regras distintas no lexer.

Referência: [W3C — Tokenization](https://www.w3.org/TR/css-syntax-3/#tokenization)

---
