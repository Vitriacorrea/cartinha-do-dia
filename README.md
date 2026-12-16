# Cartinha do Dia

Uma experiência web de pequenas mensagens diárias, criada para acompanhar momentos de reflexão e personalizar espaços digitais, inclusive páginas do Notion.

[Abrir demonstração](https://vitriacorrea.github.io/cartinha-do-dia/)

**Estágio:** aplicação estática publicada no GitHub Pages.

## Funcionalidades

- Cartinha diária selecionada de forma determinística pela data e categoria.
- Filtros por temas como criatividade, estudos, cuidado e natureza.
- Sorteio de outra mensagem.
- Salvamento local de até 50 mensagens, evitando duplicidades.
- Persistência da categoria escolhida no navegador.
- Interface responsiva com transições suaves.

## Tecnologias

HTML, CSS e JavaScript puro, Web Storage (localStorage), Fetch API e Intl.DateTimeFormat.

## Arquitetura

- `index.html`: ponto de entrada.
- `area.html`: interface, filtros, lógica de seleção e armazenamento local.
- A coleção de mensagens é carregada de uma fonte externa no GitHub; a disponibilidade dessa fonte é necessária para o funcionamento.

## Como usar

Para executar localmente, rode `python -m http.server 8000` na raiz do projeto e abra `http://localhost:8000/`. O carregamento das mensagens exige conexão com a internet.

Na página, abra a interface e selecione a categoria desejada. Use a opção de guardar para registrar uma mensagem no navegador ou tire outra cartinha para variar a seleção.

Para incorporar no Notion, use o endereço da página publicada em um bloco Embed. A persistência depende das políticas de armazenamento do navegador e do contexto de incorporação. Não há sincronização de favoritos entre dispositivos implementada.

## Privacidade e limitações

Os favoritos e preferências são armazenados localmente. O código consulta uma fonte remota para carregar mensagens. Não é necessário cadastro na interface. O projeto não possui backend próprio nem autenticação.
