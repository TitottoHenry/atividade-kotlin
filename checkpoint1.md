
## Commit 1 – Parâmetro obrigatório (Perfil)

Nesse commit foi alterado a tela de Perfil para receber um parâmetro obrigatório.

- A rota passou a ser: "perfil/{nome}"
- Ou seja, agora não dá pra acessar a tela sem passar um nome
- Também ajustei o Menu para enviar esse nome ao navegar

Na tela de Perfil eu capturei esse valor e mostrei na tela, tipo "Perfil – Nome".

---

## Commit 2 – Parâmetro opcional (Pedidos)

Aqui foi criado um parâmetro opcional na tela de Pedidos.

- A rota ficou: "pedidos?cliente={cliente}"
- Defini um valor padrão: "Cliente Genérico"

Isso significa que mesmo se eu não passar nada, a tela ainda funciona.

---

## Commit 3 – Enviando valor no parâmetro opcional

Nesse commit se começa a realmente usar o parâmetro opcional.

- Passei um valor na navegação, tipo: "pedidos?cliente=Cliente XPTO"
- A tela passou a mostrar esse valor ao invés do padrão

Aqui deu pra entender melhor como enviar dados dinamicamente.

---

## Commit 4 – Múltiplos parâmetros (Perfil)

Por último, evoluí a tela de Perfil pra receber mais de um dado.

- A rota ficou: "perfil/{nome}/{idade}"
- Agora envio nome e idade juntos

Na tela, mostrei essas informações, tipo:
"Perfil – Nome, 25 anos"

---

Com esses commits consegui entender melhor como funciona:

- Navegação com parâmetros no Compose
- Diferença entre parâmetro obrigatório e opcional
- Como enviar e recuperar dados entre telas
