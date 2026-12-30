# Anexo · Referência do painel de edição

**Os 55 formulários, campo a campo.** Este anexo é para consultar, não para ler
de uma ponta à outra. Cada formulário diz onde é que o seu conteúdo aparece no
site, o que é preciso preencher e o que é opcional.

Os campos que se repetem por todo o painel — Título, Fotografia, Descrição da
imagem, Endereço, Ícone, Posição e Estado — estão explicados uma vez no
**capítulo 6 do manual** e não se repetem aqui. Aqui ficam os campos próprios
de cada formulário, mais os que precisam de explicação.

**O painel segue a estrutura do site:** um grupo por página, pela ordem do menu.
Para mudar uma página, abre-se o grupo com o nome dela.

> Este ficheiro é **gerado** a partir de `admin/config.yml`. Não o edite à mão:
> corra `python3 gerar_manual_painel.py` depois de mexer no painel.

---


## 1 · Início

*A primeira página: as imagens do topo, as cinco áreas e o que está em destaque hoje.*

### Banners do topo

**Onde aparece:** em Início

**Tem hoje:** 4 itens

**Ficheiro:** `content/banners.json`

- **Banners** — lista · obrigatório
  As imagens grandes que rodam no topo da página inicial.
  - **Imagem de fundo** — imagem · opcional
    Larga e horizontal. Exportar até 300 KB.
  - **Descrição da imagem (acessibilidade)** — texto curto · opcional
    Descreve a imagem em poucas palavras, para quem não a vê.
  - **Etiqueta pequena** — texto curto · opcional
  - **Título** — texto curto · obrigatório
    Pode usar <em>palavra</em> para destacar uma palavra a dourado.
  - **Texto** — texto longo · opcional
  - **Botões** — lista · opcional
    - **Texto do botão** — texto curto · obrigatório
    - **Ligação** — texto curto · opcional
  - **Ocupar a largura toda** — sim/não · opcional · por omissão: `False`
    A imagem passa a fundo de largura inteira e o texto assenta por cima, à esquerda. Serve para logótipos largos.
  - **Lado da fotografia** — escolha · opcional
    Em branco alterna sozinho, um para cada lado.
  - **Mostrar o estado da Biblioteca** — sim/não · opcional · por omissão: `False`
    Em vez dos botões, mostra que está aberta agora e as regras da sala. Com a Biblioteca fechada, este cartaz sai do topo sozinho. Use num cartaz só.
  - **A imagem é um logótipo** — sim/não · opcional · por omissão: `False`
    Assenta a imagem inteira no fundo da página, sem a cortar numa caixa.
  - **Imagem esbatida ao fundo** — sim/não · opcional · por omissão: `False`
  - **É o projeto do ano** — sim/não · opcional · por omissão: `False`
    Junta ao cartaz a linha «A seguir», tirada do calendário do ano.
  - **Posição** — número · opcional
    Número. Menor aparece primeiro.
  - **Estado** — escolha · opcional · por omissão: `publicado`

### As cinco áreas

**Onde aparece:** em Início

**Tem hoje:** 5 itens

**Ficheiro:** `content/areas.json`

- **Áreas** — lista · obrigatório
  As faixas da página inicial: Encontrar, Aprender, Ler, Participar e Conhecer. Nome, frase e fotografia de fundo.
  - **Nome** — texto curto · obrigatório
  - **Frase** — texto longo · opcional
    Uma linha. Aparece quando a faixa abre.
  - **Página** — texto curto · obrigatório
    Ex.: ler.html
  - **Texto do botão** — texto curto · opcional
  - **Fotografia de fundo** — imagem · opcional
    Larga e horizontal, da própria Biblioteca. Exportar até 300 KB.
  - **Posição** — número · opcional
  - **Estado** — escolha · opcional · por omissão: `publicado`

### O que te traz cá? (atalhos do Início)

**Onde aparece:** em atalhos do Início

**Tem hoje:** 4 itens

**Ficheiro:** `content/missoes.json`

- **Atalhos** — lista · obrigatório
  Os quatro atalhos logo abaixo da entrada. Cada um diz uma necessidade, nas palavras de quem chega, e leva a uma página do site.
  - **O atalho** — texto curto · obrigatório
    Na primeira pessoa. Ex.: Quero um livro.
  - **Explicação** — texto curto · obrigatório
  - **Ícone** — escolha · obrigatório
  - **Para onde leva** — texto curto · obrigatório

### Livros da semana (Início e Encontrar)

**Onde aparece:** em Início e Encontrar

**Tem hoje:** 5 itens

**Ficheiro:** `content/livrosSemana.json`

- **Livros** — lista · obrigatório
  Livros do acervo que a equipa quer pôr à frente. Todas as segundas-feiras o Início escolhe sozinho quatro livros, tirados daqui, dos Livros em destaque e das Sugestões de leitura. Também entram no «Surpreende-me». Um livro sem capa não entra na escolha automática. Para fixar os quatro primeiros desta lista, abra «4 · Ler», «O que estamos a descobrir», e ponha os livros em «manual».
  - **Título** — texto curto · obrigatório
  - **Autor** — texto curto · opcional
  - **Capa** — imagem · opcional
    Vertical, inteira. Exportar até 300 KB. Sem capa, o livro não entra na escolha automática do Início.
  - **Descrição da imagem (acessibilidade)** — texto curto · opcional
  - **Para quem** — texto curto · opcional
    Ex.: 3.º ciclo; Secundário; Adultos e professores.
  - **Género** — texto curto · opcional
  - **Porque recomendamos** — texto longo · opcional
    Uma ou duas frases. Aparece no «Surpreende-me», no Início. O cartão da semana mostra só o para quem, o título e o autor.
  - **Endereço (opcional)** — texto curto · opcional
  - **Posição** — número · opcional
  - **Estado** — escolha · opcional · por omissão: `publicado`

### Este livro existe?, o desafio da semana (Início)

**Onde aparece:** em Início

**Ficheiro:** `content/desafio.json`

- **Desafio** — grupo · obrigatório
  Cada ronda dura uma semana e muda sozinha à segunda-feira. Quando acabam, recomeça. Confirme que os títulos inventados não existem mesmo e não os atribua a autores reais.
  - **Título** — texto curto · obrigatório
  - **O que se pede** — texto curto · obrigatório
  - **Frase final** — texto longo · opcional
  - **Estado** — escolha · opcional · por omissão: `publicado`
  - **Rondas** — lista · obrigatório
    - **Cinco livros, dois deles inventados** — lista · obrigatório
      - **Título** — texto curto · obrigatório
      - **Autor (só nos que existem)** — texto curto · opcional
      - **Este livro existe** — sim/não · opcional · por omissão: `True`

### Lido por colegas, opiniões de alunos (Início)

**Onde aparece:** em Início

**Ficheiro:** `content/opinioes.json`

- **Opiniões** — grupo · obrigatório
  Opiniões de alunos sobre livros, em duas frases. A secção só aparece quando está publicada e tem pelo menos uma opinião. Publicar só com autorização: primeiro nome e inicial, sem fotografia.
  - **Título** — texto curto · obrigatório
  - **Estado** — escolha · opcional · por omissão: `rascunho`
  - **Pergunta da votação do período** — texto curto · opcional
    Ex.: Qual destes livros recomendavas a um colega?
  - **Endereço da votação (Microsoft Forms)** — texto curto · opcional
  - **Opiniões** — lista · opcional
    - **Título do livro** — texto curto · obrigatório
    - **Autor do livro** — texto curto · opcional
    - **Opinião (duas frases)** — texto longo · obrigatório
    - **Primeiro nome e inicial** — texto curto · obrigatório
      Ex.: Maria S.
    - **Ano de escolaridade** — texto curto · opcional
      Ex.: 8.º ano. Sem a turma.

### Rotina semanal, o painel «hoje» (Início)

**Onde aparece:** em Início

**Tem hoje:** 3 itens

**Ficheiro:** `content/rotina.json`

- **Linhas do horário** — lista · obrigatório
  Dá ao Início as horas de abertura de cada dia e o que há em cada hora. Fora do horário, o painel mostra o que se pode fazer a partir de casa. As férias e os feriados estão em «Informação geral e contactos», Interrupções.
  - **Título** — texto curto · obrigatório
  - **Começa às** — texto curto · obrigatório
    Formato 24 horas: 08:30
  - **Termina às** — texto curto · obrigatório
    Formato 24 horas: 16:00
  - **Dias (1=segunda … 5=sexta)** — lista · obrigatório
    - **Dia** — número · obrigatório
  - **Onde (só para a equipa, não aparece no site)** — texto curto · opcional
  - **Tipo (só para a equipa, não aparece no site)** — texto curto · opcional
  - **Nota (só para a equipa, não aparece no site)** — texto curto · opcional

### Regras de utilização do espaço

**Onde aparece:** em Início

**Tem hoje:** 6 itens

**Ficheiro:** `content/regrasSala.json`

- **Regras** — lista · obrigatório
  As regras que aparecem no cartaz «A Biblioteca está aberta», na página inicial. Vieram do ponto 2.4.3 do Manual de Procedimentos; se o Manual mudar, mudam aqui.
  - **Regra** — texto curto · obrigatório
    Uma frase curta, na segunda pessoa ou no infinitivo.
  - **Posição** — número · opcional
    Número. Menor aparece primeiro.
  - **Estado** — escolha · opcional · por omissão: `publicado`


## 2 · Encontrar

*Como se encontra um livro: as estantes, o catálogo e o exemplo da cota.*

### Estantes

**Onde aparece:** em Encontrar

**Tem hoje:** 9 itens

**Ficheiro:** `content/estantes.json`

- **Estantes** — lista · obrigatório
  A organização física do fundo: cada classe com a sua cor e onde fica.
  - **Classe (CDU)** — texto curto · obrigatório
  - **Designação** — texto curto · obrigatório
  - **Cor da classe** — texto curto · opcional
    Código como #388E3C, igual ao da sinalética.
  - **Nome da cor** — texto curto · opcional
    Como se diz na sinalética: castanho, lilás, vermelho, amarelo, verde, azul, rosa, amarelo acastanhado, roxo.
  - **O que lá está** — texto curto · opcional
    As matérias mais representadas, separadas por · — ajuda quem não sabe o que é «Classe 3».
  - **Descrição por extenso** — texto longo · opcional
    A frase que aparece em letra pequena quando o bloco da coleção abre, em Encontrar.
  - **Exemplares** — número · opcional
    Desenha a largura do bloco na estante da página inicial.
  - **Notações principais (só para a equipa, não aparece no site)** — texto curto · opcional
  - **Posição** — número · opcional
  - **Estado** — escolha · opcional · por omissão: `publicado`

### Biblioteca Digital

**Onde aparece:** em Encontrar

**Tem hoje:** 6 itens

**Ficheiro:** `content/bibliotecaDigital.json`

- **Recursos** — lista · obrigatório
  Recursos em linha verificados pela Biblioteca. Aparecem na pesquisa do site e podem ser escolhidos em «O que estamos a descobrir». Os cartões da página Ler estão em «Plataformas de leitura».
  - **Nome** — texto curto · obrigatório
  - **Descrição breve** — texto longo · obrigatório
  - **Tipo** — escolha · obrigatório
  - **Tipo de acesso** — escolha · obrigatório
  - **Ligação** — texto curto · obrigatório
  - **Verificado pela Biblioteca** — sim/não · obrigatório · por omissão: `True`
  - **Imagem** — imagem · opcional
    Opcional. Exportar até 300 KB.
  - **Ícone** — escolha · opcional
  - **Destacar em «O que a Biblioteca está a destacar»** — sim/não · opcional · por omissão: `False`
    Aparece na montra da página Ler. Poucos e escolhidos.
  - **Posição** — número · opcional
    Número. Menor aparece primeiro; em branco vai para o fim.
  - **Estado** — escolha · opcional · por omissão: `publicado`
    Em rascunho fica escrito mas não aparece no site.

### Obras do teu ano e Paredes e a região

**Onde aparece:** em Encontrar

**Tem hoje:** 7 itens

**Ficheiro:** `content/estantesTematicas.json`

- **Estantes** — lista · obrigatório
  Só entram títulos que existem na Biblioteca. Copie a cota do catálogo tal como lá está.
  - **Nome** — texto curto · obrigatório
    Ex.: 7.º ano
  - **Onde aparece** — escolha · obrigatório
  - **Nota** — texto longo · opcional
  - **Livros** — lista · obrigatório
    - **Título** — texto curto · obrigatório
    - **Autor** — texto curto · opcional
    - **Cota** — texto curto · opcional
  - **Ligações (só em Paredes e a região)** — lista · opcional
    - **Nome** — texto curto · obrigatório
    - **Para que serve** — texto curto · opcional
    - **Endereço** — texto curto · obrigatório
    - **Imagem da página** — imagem · opcional
      A imagem da página de destino, 640 por 400 píxeis, guardada na pasta imagens/sites: enche a moldura. Vazia, o cartão mostra o nome sobre uma cor. Só com autorização de quem publica o sítio.
    - **Descrição da imagem (acessibilidade)** — texto curto · opcional
  - **Posição** — número · opcional
  - **Estado** — escolha · opcional · por omissão: `publicado`

### A prateleira do exemplo

**Onde aparece:** em Encontrar

**Ficheiro:** `content/prateleiraExemplo.json`

- **Prateleira** — grupo · obrigatório
  As lombadas que o infográfico «Da cota à estante» desenha, em Encontrar. São cotas verdadeiras do fundo, tiradas do inventário. A cota marcada como «é esta» tem de coincidir com o exemplo em Informação geral.
  - **Notação da classe** — texto curto · opcional
    Ex.: 821-3. Serve só de nota; a cor vem das Estantes.
  - **Lombadas** — lista · obrigatório
    - **Cota** — texto curto · obrigatório
      Como está na etiqueta. Ex.: 821-3 SAR/ENS
    - **Título** — texto curto · opcional
      Aparece ao passar o rato na lombada.
    - **É esta que se procura** — sim/não · opcional · por omissão: `False`


## 3 · Aprender

*Apoio ao estudo e à pesquisa: percursos, disciplinas, cidadania e a área de docentes.*

### Acesso rápido (aparece na pesquisa)

**Onde aparece:** em Aprender

**Tem hoje:** 6 itens

**Ficheiro:** `content/acessoRapido.json`

- **Atalhos** — lista · obrigatório
  Serviços que a pesquisa do site encontra. Já não têm cartões numa página: os atalhos do Início estão em «O que te traz cá?».
  - **Título** — texto curto · obrigatório
  - **Subtítulo** — texto curto · opcional
  - **Texto do botão** — texto curto · opcional
    Ex.: Pesquisar, Abrir, Consultar.
  - **Ícone** — escolha · opcional
  - **Cor do cartão** — escolha · opcional
  - **Ligação** — texto curto · opcional

### Aprender por disciplina

**Onde aparece:** em Aprender

**Tem hoje:** 16 itens

**Ficheiro:** `content/disciplinas.json`

- **Disciplinas** — lista · obrigatório
  Três a cinco recursos por disciplina. Cada ligação abre a página que interessa, diz para que anos serve e, se for o caso, que está noutra língua ou pede registo.
  - **Disciplina** — texto curto · obrigatório
  - **Ícone** — escolha · opcional
  - **Recursos** — lista · opcional
    - **Título** — texto curto · obrigatório
    - **Etiqueta** — texto curto · opcional
      Ex.: Gramática, Mapas, Simulações.
    - **Para quem** — texto curto · opcional
      Ex.: 3.º ciclo; Secundário; 7.º ao 12.º ano; Docentes.
    - **Para que serve** — texto longo · opcional
      Uma frase.
    - **Endereço** — texto curto · opcional
    - **Imagem da página** — imagem · opcional
      A imagem da página de destino, 640 por 400 píxeis, guardada na pasta imagens/sites: enche a moldura. Vazia, o cartão mostra o nome sobre uma cor. Só com autorização de quem publica o sítio.
    - **Descrição da imagem (acessibilidade)** — texto curto · opcional
  - **Posição** — número · opcional
  - **Estado** — escolha · opcional · por omissão: `publicado`

### Cidadania e Desenvolvimento

**Onde aparece:** em Aprender

**Tem hoje:** 8 itens

**Ficheiro:** `content/cidadania.json`

- **Dimensões** — lista · obrigatório
  As oito dimensões da Estratégia Nacional de Educação para a Cidadania de 2025.
  - **Dimensão** — texto curto · obrigatório
  - **Quando se trabalha** — escolha · obrigatório
  - **Ícone** — escolha · opcional
  - **O que é** — texto longo · opcional
    Uma frase.
  - **Por onde começar** — lista · opcional
    - **Nome** — texto curto · obrigatório
    - **Endereço** — texto curto · obrigatório
  - **Posição** — número · opcional
  - **Estado** — escolha · opcional · por omissão: `publicado`

### Referenciais e programas (docentes)

**Onde aparece:** em Aprender

**Tem hoje:** 12 itens

**Ficheiro:** `content/guioes.json`

- **Referenciais e programas** — lista · obrigatório
  As duas faixas que aparecem por baixo dos pedidos, na área de docentes de Aprender.
  - **Título** — texto curto · obrigatório
  - **Faixa** — escolha · opcional · por omissão: `referenciais`
  - **Descrição** — texto longo · opcional
  - **Ligação** — texto curto · opcional
  - **Fonte** — texto curto · opcional
    Quem publica. Ex.: Rede de Bibliotecas Escolares.
  - **Etiqueta** — texto curto · opcional
    Ex.: Referencial oficial, Guião, Recursos selecionados.
  - **Ícone** — escolha · opcional
  - **Imagem da página** — imagem · opcional
    A imagem da página de destino, 640 por 400 píxeis, guardada na pasta imagens/sites: enche a moldura. Vazia, o cartão mostra o nome sobre uma cor. Só com autorização de quem publica o sítio.
  - **Descrição da imagem (acessibilidade)** — texto curto · opcional
    O que se vê na imagem, para quem não a vê.
  - **Posição** — número · opcional
  - **Estado** — escolha · opcional · por omissão: `publicado`

### Percursos «hoje quero…»

**Onde aparece:** em Aprender

**Tem hoje:** 6 itens

**Ficheiro:** `content/percursos.json`

- **Percursos** — lista · obrigatório
  - **Identificador** — texto curto · obrigatório
    Sem espaços nem acentos: trabalho, teste, citar.
  - **Quero…** — texto curto · obrigatório
  - **Resumo** — texto longo · obrigatório
  - **Ícone** — texto curto · opcional
  - **Duração** — texto curto · opcional
  - **Ainda em preparação** — sim/não · opcional · por omissão: `False`
  - **Nota (só se estiver em preparação)** — texto curto · opcional
  - **Atalho no fim do percurso** — texto curto · opcional
    Endereço para onde o botão de fecho leva.
  - **Texto do atalho** — texto curto · opcional
  - **Passos** — lista · opcional
    - **Número** — texto curto · obrigatório
    - **Título** — texto curto · obrigatório
    - **Texto** — texto longo · obrigatório
      Aceita <em>itálico</em> e <br> para mudar de linha.
    - **Recursos deste passo** — lista · opcional
      - **Nome** — texto curto · obrigatório
      - **Ligação** — texto curto · opcional
  - **Posição** — número · opcional
    Número. Menor aparece primeiro; em branco vai para o fim.
  - **Estado** — escolha · opcional · por omissão: `publicado`
    Em rascunho fica escrito mas não aparece no site.

### Literacia digital

**Onde aparece:** em Aprender

**Tem hoje:** 6 itens

**Ficheiro:** `content/literaciaPercurso.json`

- **Etapas** — lista · obrigatório
  - **Número** — texto curto · obrigatório
  - **Título** — texto curto · obrigatório
  - **Texto** — texto longo · obrigatório
  - **Ícone** — texto curto · opcional

### Trabalhar com a Biblioteca (docentes)

**Onde aparece:** em Aprender

**Tem hoje:** 6 itens

**Ficheiro:** `content/docentes.json`

- **Pedidos** — lista · obrigatório
  Os pedidos que os docentes podem fazer à Biblioteca. Cada um diz o que é, o que é preciso e para onde vai. Os endereços dos formulários estão em «Informação geral e contactos»; enquanto estiverem vazios, o botão escreve à Biblioteca.
  - **Título** — texto curto · obrigatório
  - **O que é** — texto longo · opcional
  - **O que é preciso** — texto longo · opcional
    Formulário, antecedência, limites. É o que evita um pedido mal feito.
  - **Procedimento do Manual** — texto curto · opcional
    Ex.: POP-ART-01 · F07. Aparece em letra pequena no cartão.
  - **Ícone** — escolha · opcional
  - **Texto do botão** — texto curto · opcional
    Ex.: Propor uma sessão
  - **Que formulário usa** — escolha · opcional
    O endereço vem de «Informação geral». Deixe vazio se usar a Ligação direta abaixo.
  - **Ligação direta** — texto curto · opcional
    Só se o destino não for um formulário. Ex.: #objetivos
  - **Assunto do correio** — texto curto · opcional
    Preenche o assunto quando não houver formulário.
  - **Posição** — número · opcional
  - **Estado** — escolha · opcional · por omissão: `publicado`

### A Biblioteca explica

**Onde aparece:** em Aprender

**Tem hoje:** 6 itens

**Ficheiro:** `content/explica.json`

- **Explicações** — lista · obrigatório
  Respostas curtas às dúvidas que chegam mais vezes ao balcão. Aparecem na página Aprender.
  - **A pergunta** — texto curto · obrigatório
    Escrever como a pergunta chega ao balcão. Ex.: Posso usar qualquer imagem que encontre?
  - **Categoria** — texto curto · opcional
    Ex.: Pesquisa · Escrita · Direitos · Biblioteca.
  - **Ícone** — texto curto · opcional
    escudo · ficheiro · cadeado · cerebro · balao · local · info
  - **Resposta em uma linha** — texto longo · opcional
    O essencial, para quem não abre a explicação.
  - **A explicação** — texto longo · opcional
    Parágrafos separados por linha em branco. **entre asteriscos** fica a negrito.
  - **Onde saber mais** — lista · obrigatório
    - **Nome** — texto curto · obrigatório
    - **Endereço** — texto curto · obrigatório
      Endereço real e verificado, ou uma âncora do site.
  - **Destacar** — sim/não · opcional · por omissão: `False`
  - **Posição** — número · opcional
    Número. Menor aparece primeiro; em branco vai para o fim.
  - **Estado** — escolha · opcional · por omissão: `publicado`
    Em rascunho fica escrito mas não aparece no site.


## 4 · Ler

*O que a Biblioteca dá a ler e a ouvir, em papel e em ecrã.*

### O que estamos a descobrir

**Onde aparece:** em Ler

**Ficheiro:** `content/semana.json`

- **A descoberta da semana** — grupo · obrigatório
  Quatro escolhas da equipa, uma por formato. Aparecem as quatro na página Ler e as duas primeiras no Início. São referências, não cópias.
  - **Livros da semana, no Início** — escolha · opcional · por omissão: `automatica`
    Automática: quatro livros diferentes todas as segundas-feiras, tirados dos Livros da semana, dos Livros em destaque e das Sugestões de leitura. Manual: ficam sempre os quatro primeiros de Livros da semana.
  - **Período** — texto curto · opcional
    Ex.: Setembro de 2026. Só para a equipa se orientar.
  - **Frase de abertura** — texto longo · opcional
  - **Estado** — escolha · opcional · por omissão: `publicado`
    Em rascunho, a secção desaparece do site.
  - **Escolhas** — lista · obrigatório
    - **Rótulo** — texto curto · obrigatório
      Ex.: Audiolivro da semana.
    - **Ícone** — texto curto · opcional
    - **Onde vive a ficha** — escolha · obrigatório
    - **Título da ficha** — texto curto · obrigatório
      Escrito tal e qual como está na ficha.
    - **Porque é esta a escolha (não aparece neste cartão)** — texto longo · opcional
      Desde 31/08/2026 o cartão mostra só a etiqueta do formato, o título e o autor. Esta frase fica guardada, e é ela que aparece na ficha da própria obra, na página Ler.

### Sugestões de leitura

**Onde aparece:** em Ler

**Tem hoje:** 3 itens

**Ficheiro:** `content/sugestoesLeitura.json`

- **Faixas** — lista · obrigatório
  As listas por ano de escolaridade, na página Ler. Os livros com capa entram também na escolha semanal do Início e no «Surpreende-me».
  - **Nome da faixa** — texto curto · obrigatório
  - **Subtítulo** — texto curto · opcional
  - **Livros** — lista · obrigatório
    - **Título** — texto curto · opcional
    - **Autor** — texto curto · opcional
    - **Capa** — imagem · opcional
      Vertical, 2:3. Até 120 KB.
    - **Descrição da capa** — texto curto · opcional
    - **Ligação** — texto curto · opcional
  - **Posição** — número · opcional
    Número. Menor aparece primeiro; em branco vai para o fim.
  - **Estado** — escolha · opcional · por omissão: `publicado`
    Em rascunho fica escrito mas não aparece no site.

### Livros em destaque (Ler e Encontrar)

**Onde aparece:** em Ler e Encontrar

**Tem hoje:** 4 itens

**Ficheiro:** `content/destaquesLer.json`

- **Livros** — lista · obrigatório
  Livros em papel, no topo da página Ler. Entram também na escolha semanal do Início e no «Surpreende-me». Confirme a cota no catálogo antes de a escrever: é ela que leva o aluno à estante.
  - **Título** — texto curto · obrigatório
  - **Autor** — texto curto · opcional
  - **Cota** — texto curto · opcional
    Como está na etiqueta da lombada. Ex.: 821-3 FER/APA
  - **Capa** — imagem · opcional
    Exportar até 300 KB. Sem capa, o cartão mostra um marcador discreto.
  - **Descrição da imagem (acessibilidade)** — texto curto · opcional
  - **Para quem** — texto curto · opcional
    Ex.: 3.º ciclo; Secundário; Adultos e professores.
  - **A razão em duas palavras** — texto curto · opcional
    Ex.: Do programa; Para começar. Nunca só popularidade.
  - **Porque é que a Biblioteca recomenda isto?** — texto longo · opcional
    Uma ou duas frases nossas, para alunos.
  - **Posição** — número · opcional
  - **Estado** — escolha · opcional · por omissão: `publicado`

### Plataformas de leitura (Ler)

**Onde aparece:** em Ler

**Tem hoje:** 12 itens

**Ficheiro:** `content/plataformas.json`

- **Plataformas** — lista · obrigatório
  Os sítios onde se lê, ouve e vê, agrupados nos três separadores da página Ler. São plataformas, não obras: uma obra envelhece e um endereço morre, uma plataforma dura.
  - **Nome** — texto curto · obrigatório
  - **Separador** — escolha · obrigatório
  - **Descrição** — texto longo · opcional
    Uma ou duas frases. O que lá está e para que serve.
  - **Condições de acesso** — texto curto · opcional
    Separe por · . O PRIMEIRO pedaço vira a etiqueta do cartão, porque é o que decide se a pessoa pode usar aquilo; o resto fica em letra pequena. Ex.: Acesso livre · Sem registo · ePub, Kindle, HTML
  - **Endereço** — texto curto · obrigatório
    Confirme que abre antes de gravar. Um endereço morto é pior do que nenhum.
  - **Imagem da página** — imagem · opcional
    A imagem da página de destino, 640 por 400 píxeis, guardada na pasta imagens/sites: enche a moldura. Vazia, o cartão mostra o nome sobre uma cor. Só com autorização de quem publica o sítio.
  - **Descrição da imagem (acessibilidade)** — texto curto · opcional
  - **Posição** — número · opcional
  - **Estado** — escolha · opcional · por omissão: `publicado`

### Livros digitais

**Onde aparece:** em Ler

**Tem hoje:** 15 itens

**Ficheiro:** `content/livrosDigitais.json`

- **Livros digitais** — lista · obrigatório
  Obras completas de acesso livre e legal, para ler no ecrã. A ficha só aparece no site quando é escolhida em «O que estamos a descobrir», e mostra a capa, o título e o autor. Os outros campos ficam guardados.
  - **Título** — texto curto · obrigatório
  - **Autor** — texto curto · opcional
  - **Capa** — imagem · opcional
    Exportar até 300 KB. O painel escreve o caminho sozinho.
  - **Descrição da imagem (acessibilidade)** — texto curto · opcional
    O que se vê na imagem, para quem não a vê. Não é a recomendação.
  - **Porque é que a Biblioteca recomenda isto?** — texto longo · opcional
    Uma ou duas frases nossas, para alunos. Não copiar do site de origem.
  - **Para quem** — texto curto · opcional
    Ex.: 10.º ao 12.º ano; todos os anos.
  - **Género ou tema** — texto curto · opcional
  - **Fonte ou plataforma** — texto curto · opcional
    Quem disponibiliza. Ex.: Imprensa Nacional, RTP Antena 2.
  - **Endereço (URL)** — texto curto · opcional
    O endereço real e verificado. Uma ligação inventada é pior do que uma ficha por preencher.
  - **Texto do botão** — texto curto · opcional
    Ex.: Ler online, Ouvir. Por omissão: Abrir.
  - **Destacar em «O que a Biblioteca está a destacar»** — sim/não · opcional · por omissão: `False`
    Aparece na montra da página Ler. Poucos e escolhidos.
  - **Direitos ou licença** — texto curto · opcional
  - **Motivo do destaque (2 a 4 palavras)** — texto curto · opcional
    Ex.: Ligação ao currículo; Excelente para começar; Recurso pouco conhecido. Aparece no cartão.
  - **Relaciona-se com** — texto curto · opcional
    Disciplinas ou temas, separados por vírgula. Ex.: Português, História.
  - **Posição** — número · opcional
    Número. Menor aparece primeiro; em branco vai para o fim.
  - **Estado** — escolha · opcional · por omissão: `publicado`
    Em rascunho fica escrito mas não aparece no site.

### Audiolivros

**Onde aparece:** em Ler

**Tem hoje:** 12 itens

**Ficheiro:** `content/audiolivros.json`

- **Audiolivros** — lista · obrigatório
  Histórias para ouvir, de fontes legais. A ficha só aparece no site quando é escolhida em «O que estamos a descobrir», e mostra a capa, o título e o autor. Os outros campos ficam guardados.
  - **Título** — texto curto · obrigatório
  - **Autor** — texto curto · opcional
  - **Capa** — imagem · opcional
    Exportar até 300 KB. O painel escreve o caminho sozinho.
  - **Descrição da imagem (acessibilidade)** — texto curto · opcional
    O que se vê na imagem, para quem não a vê. Não é a recomendação.
  - **Porque é que a Biblioteca recomenda isto?** — texto longo · opcional
    Uma ou duas frases nossas, para alunos. Não copiar do site de origem.
  - **Para quem** — texto curto · opcional
    Ex.: 10.º ao 12.º ano; todos os anos.
  - **Género ou tema** — texto curto · opcional
  - **Lido por** — texto curto · opcional
  - **Duração** — texto curto · opcional
    Ex.: 4 h 24 min; 33 min.
  - **Fonte ou plataforma** — texto curto · opcional
    Quem disponibiliza. Ex.: Imprensa Nacional, RTP Antena 2.
  - **Endereço (URL)** — texto curto · opcional
    O endereço real e verificado. Uma ligação inventada é pior do que uma ficha por preencher.
  - **Texto do botão** — texto curto · opcional
    Ex.: Ler online, Ouvir. Por omissão: Abrir.
  - **Destacar em «O que a Biblioteca está a destacar»** — sim/não · opcional · por omissão: `False`
    Aparece na montra da página Ler. Poucos e escolhidos.
  - **Direitos ou licença** — texto curto · opcional
  - **Motivo do destaque (2 a 4 palavras)** — texto curto · opcional
    Ex.: Ligação ao currículo; Excelente para começar; Recurso pouco conhecido. Aparece no cartão.
  - **Relaciona-se com** — texto curto · opcional
    Disciplinas ou temas, separados por vírgula. Ex.: Português, História.
  - **Posição** — número · opcional
    Número. Menor aparece primeiro; em branco vai para o fim.
  - **Estado** — escolha · opcional · por omissão: `publicado`
    Em rascunho fica escrito mas não aparece no site.

### Podcasts

**Onde aparece:** em Ler

**Tem hoje:** 4 itens

**Ficheiro:** `content/podcasts.json`

- **Podcasts** — lista · obrigatório
  Conversas sobre livros, autores e ideias. A ficha só aparece no site quando é escolhida em «O que estamos a descobrir», e mostra a capa, o título e o autor. Os outros campos ficam guardados.
  - **Título** — texto curto · obrigatório
  - **Autor ou emissora** — texto curto · opcional
  - **Imagem** — imagem · opcional
    Exportar até 300 KB. O painel escreve o caminho sozinho.
  - **Descrição da imagem (acessibilidade)** — texto curto · opcional
    O que se vê na imagem, para quem não a vê. Não é a recomendação.
  - **Porque é que a Biblioteca recomenda isto?** — texto longo · opcional
    Uma ou duas frases nossas, para alunos. Não copiar do site de origem.
  - **Para quem** — texto curto · opcional
    Ex.: 10.º ao 12.º ano; todos os anos.
  - **Género ou tema** — texto curto · opcional
  - **Duração ou periodicidade** — texto curto · opcional
  - **Fonte ou plataforma** — texto curto · opcional
    Quem disponibiliza. Ex.: Imprensa Nacional, RTP Antena 2.
  - **Endereço (URL)** — texto curto · opcional
    O endereço real e verificado. Uma ligação inventada é pior do que uma ficha por preencher.
  - **Texto do botão** — texto curto · opcional
    Ex.: Ler online, Ouvir. Por omissão: Abrir.
  - **Destacar em «O que a Biblioteca está a destacar»** — sim/não · opcional · por omissão: `False`
    Aparece na montra da página Ler. Poucos e escolhidos.
  - **Direitos ou licença** — texto curto · opcional
  - **Motivo do destaque (2 a 4 palavras)** — texto curto · opcional
    Ex.: Ligação ao currículo; Excelente para começar; Recurso pouco conhecido. Aparece no cartão.
  - **Relaciona-se com** — texto curto · opcional
    Disciplinas ou temas, separados por vírgula. Ex.: Português, História.
  - **Posição** — número · opcional
    Número. Menor aparece primeiro; em branco vai para o fim.
  - **Estado** — escolha · opcional · por omissão: `publicado`
    Em rascunho fica escrito mas não aparece no site.

### Leitura acessível

**Onde aparece:** em Ler

**Tem hoje:** 4 itens

**Ficheiro:** `content/leituraAcessivel.json`

- **Leitura acessível** — lista · obrigatório
  Recursos e formatos para diferentes formas de aceder à leitura. A ficha só aparece no site quando é escolhida em «O que estamos a descobrir», e mostra a capa, o título e o autor. Os outros campos ficam guardados.
  - **Título** — texto curto · obrigatório
  - **Autor ou entidade** — texto curto · opcional
  - **Imagem** — imagem · opcional
    Exportar até 300 KB. O painel escreve o caminho sozinho.
  - **Descrição da imagem (acessibilidade)** — texto curto · opcional
    O que se vê na imagem, para quem não a vê. Não é a recomendação.
  - **Porque é que a Biblioteca recomenda isto?** — texto longo · opcional
    Uma ou duas frases nossas, para alunos. Não copiar do site de origem.
  - **Para quem** — texto curto · opcional
    Ex.: 10.º ao 12.º ano; todos os anos.
  - **Género ou tema** — texto curto · opcional
  - **Fonte ou plataforma** — texto curto · opcional
    Quem disponibiliza. Ex.: Imprensa Nacional, RTP Antena 2.
  - **Endereço (URL)** — texto curto · opcional
    O endereço real e verificado. Uma ligação inventada é pior do que uma ficha por preencher.
  - **Texto do botão** — texto curto · opcional
    Ex.: Ler online, Ouvir. Por omissão: Abrir.
  - **Destacar em «O que a Biblioteca está a destacar»** — sim/não · opcional · por omissão: `False`
    Aparece na montra da página Ler. Poucos e escolhidos.
  - **Direitos ou licença** — texto curto · opcional
  - **Motivo do destaque (2 a 4 palavras)** — texto curto · opcional
    Ex.: Ligação ao currículo; Excelente para começar; Recurso pouco conhecido. Aparece no cartão.
  - **Relaciona-se com** — texto curto · opcional
    Disciplinas ou temas, separados por vírgula. Ex.: Português, História.
  - **Posição** — número · opcional
    Número. Menor aparece primeiro; em branco vai para o fim.
  - **Estado** — escolha · opcional · por omissão: `publicado`
    Em rascunho fica escrito mas não aparece no site.


## 5 · Participar

*O que está a acontecer: notícias, agenda, exposições, projetos e trabalhos dos alunos.*

### Notícias

**Onde aparece:** em Participar

**Tem hoje:** 10 itens

**Ficheiro:** `content/noticias.json`

- **Notícias** — lista · obrigatório
  O que JÁ aconteceu. O que vai acontecer vai para a Agenda. Não há rascunho: ao guardar, a notícia sai logo. As três mais recentes aparecem no Início.
  - **Título** — texto curto · obrigatório
  - **Data** — data · obrigatório
    Define a ordem. A mais recente aparece primeiro.
  - **Data como aparece no site** — texto curto · obrigatório
    Ex.: 14 out 2026
  - **Categoria** — escolha · obrigatório
  - **Resumo** — texto longo · obrigatório
  - **Fotografia** — imagem · opcional
    Opcional: sem fotografia, a notícia mostra só o texto. Só com consentimento RGPD registado. Exportar até 300 KB.
  - **Descrição da imagem (acessibilidade)** — texto curto · opcional
    O que se vê na imagem, para quem não a vê.
  - **Emoji (já não aparece no site)** — texto curto · opcional · por omissão: `📖`
  - **Cor (se não houver fotografia)** — escolha · opcional
  - **Ligação (opcional)** — texto curto · opcional
  - **É um exemplo por substituir** — sim/não · opcional · por omissão: `False`

### Agenda (Participar e Conhecer)

**Onde aparece:** em Participar e Conhecer

**Tem hoje:** 10 itens

**Ficheiro:** `content/agenda.json`

- **Eventos** — lista · obrigatório
  O que VAI acontecer. Alimenta «As próximas datas», em Participar, com os prazos dos concursos e das iniciativas. Sai sozinho quando a data passa.
  - **Dia** — texto curto · obrigatório
    Ex.: 14
  - **Mês** — escolha · obrigatório
  - **Ano** — texto curto · obrigatório
    Ex.: 2026
  - **Título** — texto curto · obrigatório
  - **Último dia (se durar vários)** — data · opcional
    O evento fica no site até este dia. Vazio, sai no dia seguinte à data de cima.
  - **Local e hora** — texto curto · opcional
    Ex.: Biblioteca · 14h30
  - **Ligação (opcional)** — texto curto · opcional

### Calendário do ano letivo

**Onde aparece:** em Participar

**Tem hoje:** 10 itens

**Ficheiro:** `content/calendarioAno.json`

- **Meses** — lista · obrigatório
  - **Mês** — texto curto · obrigatório
  - **Ano** — texto curto · obrigatório
  - **Lema do mês** — texto curto · obrigatório
  - **Descrição** — texto longo · obrigatório
  - **Ícone** — texto curto · opcional
  - **Atividades** — lista · obrigatório
    - **Nome** — texto curto · obrigatório
    - **Público-alvo** — texto curto · obrigatório
    - **Domínio do PAA** — escolha · obrigatório
    - **Tema** — escolha · obrigatório

### Temas do calendário

**Onde aparece:** em Participar

**Tem hoje:** 6 itens

**Ficheiro:** `content/temasAtividades.json`

- **Temas** — lista · obrigatório
  - **Identificador** — texto curto · obrigatório
  - **Nome** — texto curto · obrigatório
  - **Ícone** — texto curto · opcional

### Exposições

**Onde aparece:** em Participar

**Tem hoje:** 2 itens

**Ficheiro:** `content/exposicoes.json`

- **Exposições** — lista · obrigatório
  O registo de cada exposição, que a pesquisa do site encontra. As fotografias que se veem na página estão em «Exposições · fotografias».
  - **Título** — texto curto · obrigatório
  - **Período** — texto curto · obrigatório
    Ex.: Março de 2026
  - **Descrição** — texto longo · obrigatório
  - **Fotografias** — lista · opcional
    - **Fotografia** — imagem · opcional
    - **Descrição da imagem** — texto curto · opcional

### Exposições · fotografias

**Onde aparece:** em Participar

**Tem hoje:** 9 itens

**Ficheiro:** `content/exposicaoFotos.json`

- **Fotografias** — lista · obrigatório
  As fotografias das exposições, na página Participar. Aparecem uma de cada vez, com legenda e setas.
  - **Fotografia** — imagem · obrigatório
    Exportar até 400 KB. O painel escreve o caminho sozinho.
  - **Legenda** — texto curto · opcional
    A frase que aparece por baixo da imagem.
  - **Descrição da imagem (acessibilidade)** — texto curto · opcional
    O que se vê na imagem, para quem não a vê.
  - **Posição** — número · opcional
    Número. Menor aparece primeiro.
  - **Estado** — escolha · opcional · por omissão: `publicado`

### Trabalhos dos alunos

**Onde aparece:** em Participar

**Tem hoje:** 4 itens

**Ficheiro:** `content/galeriaAlunos.json`

- **Faixas** — lista · obrigatório
  A secção só aparece em Participar quando houver pelo menos um trabalho verdadeiro. Até lá fica escondida.
  - **Nome da faixa** — texto curto · obrigatório
  - **Ícone** — texto curto · opcional
  - **Subtítulo** — texto curto · opcional
  - **Texto quando a faixa está vazia** — texto longo · opcional
    Aparece no lugar dos trabalhos enquanto não houver nenhum publicado.
  - **Trabalhos** — lista · obrigatório
    - **Título** — texto curto · opcional
    - **Turma** — texto curto · opcional
    - **Quem fez** — texto curto · opcional
      Primeiro nome e inicial do apelido, nunca o nome completo (RGPD).
    - **Nasceu em que atividade** — texto curto · opcional
      Ex.: Semana da Leitura; Clube de Leitura.
    - **O que é este trabalho?** — texto longo · opcional
      Uma ou duas frases sobre o trabalho. É o que o valoriza.
    - **Destacar este trabalho** — sim/não · opcional · por omissão: `False`
    - **Ano letivo** — texto curto · opcional
    - **Miniatura** — imagem · opcional
    - **Descrição da imagem** — texto curto · opcional
    - **Ligação** — texto curto · opcional
    - **É o cartão-modelo** — sim/não · opcional · por omissão: `False`
      Deixe ligado só no exemplo. Desligue quando puser um trabalho a sério.
  - **Posição** — número · opcional
    Número. Menor aparece primeiro; em branco vai para o fim.
  - **Estado** — escolha · opcional · por omissão: `publicado`
    Em rascunho fica escrito mas não aparece no site.

### Projetos da Biblioteca (Participar e Início)

**Onde aparece:** em Participar e Início

**Tem hoje:** 8 itens

**Ficheiro:** `content/projetos.json`

- **Projetos** — lista · obrigatório
  - **Nome** — texto curto · obrigatório
  - **Descrição** — texto longo · obrigatório
  - **Estado** — escolha · obrigatório
  - **Ligação** — texto curto · opcional
  - **É o projeto do ano** — sim/não · opcional · por omissão: `False`
    Tem caixa própria no topo de Participar e não se repete na lista.
  - **Imagem** — imagem · opcional
    Opcional. Exportar até 300 KB.
  - **Descrição da imagem (acessibilidade)** — texto curto · opcional
    O que se vê na imagem, para quem não a vê.
  - **Ícone** — escolha · opcional

### Concursos do concelho e da escola

**Onde aparece:** em Participar

**Tem hoje:** 2 itens

**Ficheiro:** `content/concursos.json`

- **Concursos** — lista · obrigatório
  - **Nome** — texto curto · obrigatório
  - **Estado** — escolha · obrigatório
  - **Quando** — texto curto · obrigatório
  - **Para quem** — texto curto · obrigatório
  - **Descrição** — texto longo · obrigatório
  - **Último dia** — data · opcional
    Aparece em «As próximas datas» e, depois deste dia, o cartão sai do site sozinho.
  - **Ligação** — texto curto · opcional

### Iniciativas de fora (Participar)

**Onde aparece:** em Participar

**Tem hoje:** 13 itens

**Ficheiro:** `content/iniciativasNacionais.json`

- **Iniciativas** — lista · obrigatório
  Só o que serve o 3.º ciclo ou o secundário e tem inscrição ou data este ano. Rever no início de cada ano letivo. Os programas para docentes estão em Aprender, em «Referenciais e programas».
  - **Nome** — texto curto · obrigatório
  - **Área** — escolha · obrigatório
  - **Descrição** — texto longo · obrigatório
  - **Para quem** — texto curto · opcional
    Ex.: 3.º ciclo e secundário.
  - **Prazo ou data** — texto curto · opcional
    Como se lê no cartão. Ex.: Até 24 de março.
  - **Último dia** — data · opcional
    Aparece em «As próximas datas» e, depois deste dia, o cartão sai do site sozinho.
  - **Estado** — escolha · opcional · por omissão: `publicado`
    Em rascunho fica escrita mas não aparece no site.
  - **Ligação oficial** — texto curto · opcional
  - **Ícone** — escolha · opcional

### Palavras em Ação · apresentação

**Onde aparece:** em Participar

**Tem hoje:** 6 itens

**Ficheiro:** `content/apresentacaoProjeto.json`

- **Cartões** — lista · obrigatório
  A apresentação do projeto, na página Participar: um cartão por ideia, em texto. A imagem é opcional.
  - **Para quem e quando** — texto curto · opcional
    A linha pequena por cima do título. Ex.: 8.º ano · fevereiro.
  - **Título** — texto curto · obrigatório
  - **Texto** — texto longo · obrigatório
    Duas ou três frases.
  - **Imagem** — imagem · opcional
    Opcional. Exportar até 400 KB. Com alunos, só com autorização.
  - **Descrição da imagem (acessibilidade)** — texto curto · opcional
    O que se vê na imagem, para quem não a vê.
  - **Posição** — número · opcional
    Número. Menor aparece primeiro.
  - **Estado** — escolha · opcional · por omissão: `publicado`

### Arquivo por ano letivo

**Onde aparece:** em Participar

**Tem hoje:** 2 itens

**Ficheiro:** `content/arquivoAnos.json`

- **Anos letivos** — lista · obrigatório
  - **Ano letivo** — texto curto · obrigatório
  - **Estado** — texto curto · obrigatório
  - **Resumo do ano** — texto longo · obrigatório
  - **Destaques** — lista · opcional
    - **Nome** — texto curto · obrigatório
    - **Quando** — texto curto · obrigatório
    - **Descrição** — texto longo · obrigatório
    - **Fotografia** — imagem · opcional
    - **Descrição da imagem** — texto curto · opcional
    - **Ligação** — texto curto · opcional


## 6 · Conhecer

*A Biblioteca, o espaço, as pessoas e os documentos que a regem.*

### O que fazemos (seis áreas)

**Onde aparece:** em Conhecer

**Tem hoje:** 6 itens

**Ficheiro:** `content/pilares.json`

- **Áreas de trabalho** — lista · obrigatório
  - **Nome** — texto curto · obrigatório
  - **Descrição** — texto longo · obrigatório
  - **Logótipo da plataforma** — imagem · opcional
  - **Descrição da imagem** — texto curto · opcional
  - **Ícone** — texto curto · opcional

### Zonas do espaço

**Onde aparece:** em Conhecer

**Tem hoje:** 4 itens

**Ficheiro:** `content/zonas.json`

- **Zonas** — lista · obrigatório
  - **Nome da zona** — texto curto · obrigatório
  - **Descrição** — texto longo · obrigatório
  - **Fotografia** — imagem · opcional
  - **Descrição da imagem** — texto curto · opcional

### Galeria de fotografias

**Onde aparece:** em Conhecer

**Tem hoje:** 8 itens

**Ficheiro:** `content/galeria.json`

- **Fotografias** — lista · obrigatório
  - **Fotografia** — imagem · opcional
  - **Descrição da imagem (acessibilidade)** — texto curto · opcional
  - **Legenda** — texto curto · obrigatório

### Como funciona (quatro passos)

**Onde aparece:** em Conhecer

**Tem hoje:** 4 itens

**Ficheiro:** `content/passos.json`

- **Passos** — lista · obrigatório
  - **Número** — texto curto · obrigatório
  - **Título** — texto curto · obrigatório
  - **Texto** — texto longo · obrigatório

### Perguntas frequentes

**Onde aparece:** em Conhecer

**Tem hoje:** 6 itens

**Ficheiro:** `content/faq.json`

- **Perguntas** — lista · obrigatório
  - **Identificador** — texto curto · opcional
    Só para ligar diretamente a esta resposta: conhecer.html#agenda-faq=familias. Não mudar «familias»: é usado no Início.
  - **Pergunta** — texto curto · obrigatório
  - **Resposta** — texto longo · obrigatório

### Equipa da Biblioteca

**Onde aparece:** em Conhecer

**Tem hoje:** 4 itens

**Ficheiro:** `content/equipa.json`

- **Pessoas** — lista · obrigatório
  - **Nome** — texto curto · obrigatório
  - **Iniciais** — texto curto · obrigatório
    Duas letras: CC, CF, AO.
  - **Função** — texto curto · obrigatório
  - **Detalhe (abre na janela)** — texto longo · obrigatório

### Documentos oficiais

**Onde aparece:** em Conhecer

**Tem hoje:** 7 itens

**Ficheiro:** `content/documentos.json`

- **Documentos** — lista · obrigatório
  Os PDF vivem no OneDrive. Aqui cola-se apenas a ligação de partilha.
  - **Título** — texto curto · obrigatório
  - **Ligação de partilha do OneDrive** — texto curto · opcional
    Vazio = aparece como «brevemente disponível».

### Projetos da escola

**Onde aparece:** em Conhecer

**Tem hoje:** 8 itens

**Ficheiro:** `content/projetosEscola.json`

- **Projetos** — lista · obrigatório
  - **Nome** — texto curto · obrigatório
  - **Ligação** — texto curto · opcional
  - **Descrição** — texto longo · opcional
  - **Grupo** — texto curto · opcional
    Clubes, Projetos ou Parceiros. Agrupa os cartões na página.
  - **Imagem** — imagem · opcional
    Opcional. Exportar até 300 KB.
  - **Ícone** — escolha · opcional


## Em todo o site

*O que não pertence a uma página só: contactos, cartões fixos e a área da equipa.*

### Informação geral e contactos

**Onde aparece:** em todas as páginas

**Ficheiro:** `content/info.json`

- **Informação** — grupo · obrigatório
  Contactos, horário, equipa, redes sociais e endereços usados em todo o site.
  - **Nome** — texto curto · obrigatório
  - **Escola** — texto curto · obrigatório
  - **Correio eletrónico** — texto curto · obrigatório
  - **Telefone** — texto curto · obrigatório
  - **Horário (curto)** — texto curto · obrigatório
  - **Horário (versão longa)** — texto longo · obrigatório
  - **Interrupções letivas e feriados** — lista · opcional
    Nestes dias o site diz que a Biblioteca está fechada e quando volta a abrir. Atualizar em cada ano letivo.
    - **Nome** — texto curto · obrigatório
      Ex.: Interrupção letiva do Natal
    - **Primeiro dia fechado** — data · obrigatório
    - **Último dia fechado** — data · obrigatório
  - **Última verificação das ligações** — texto curto · opcional
    Ex.: 29 de dezembro de 2026. Aparece em Aprender e em Ler. Verificar em setembro e em fevereiro.
  - **Localização** — texto curto · obrigatório
  - **Lugares** — texto curto · obrigatório
  - **Código RBE** — texto curto · obrigatório
  - **Atendimento (curto)** — texto curto · opcional
  - **Atendimento, versão longa (guardado, não aparece no site)** — texto longo · opcional
  - **Cota de exemplo** — texto curto · opcional
    Alimenta o infográfico «Da cota à estante», em Encontrar. Confirme-a no catálogo.
  - **Equipa (guardado, não aparece no site)** — lista · obrigatório
    A equipa que se vê em Conhecer está em «6 · Conhecer», «Equipa da Biblioteca».
    - **Função** — texto curto · obrigatório
    - **Nome** — texto curto · obrigatório
  - **Missão, texto completo (guardado, não aparece no site)** — texto longo · obrigatório
  - **Missão, versão curta (guardado, não aparece no site)** — texto longo · obrigatório
  - **Instagram** — texto curto · opcional
  - **Facebook** — texto curto · opcional
  - **Canal de YouTube** — texto curto · opcional
  - **Site da escola** — texto curto · opcional
  - **Catálogo — pesquisa simples** — texto curto · opcional
  - **Catálogo — pesquisa avançada** — texto curto · opcional
  - **Biblioteca Municipal** — texto curto · opcional
  - **Portal RBE** — texto curto · opcional
  - **PNL2027** — texto curto · opcional
  - **DGE** — texto curto · opcional
  - **Mapa** — texto curto · opcional
  - **Formulário: reservar a Biblioteca para uma turma** — texto curto · opcional
    Endereço do Microsoft Forms. Alimenta o bloco «Trabalhar com a Biblioteca», em Aprender. Se ficar vazio, o site usa o correio.
  - **Formulário: pedir ajuda a encontrar ou a pesquisar** — texto curto · opcional
    Endereço do Microsoft Forms. É o botão de ajuda em Encontrar. Se ficar vazio, o site usa o correio.
  - **Formulário: sessão de articulação curricular (F07)** — texto curto · opcional
    Para docentes. Se ficar vazio, o site usa o correio.
  - **Formulário: requisitar livros para a aula (F08)** — texto curto · opcional
    Para docentes. Se ficar vazio, o site usa o correio.
  - **Formulário: sugerir uma aquisição (F03)** — texto curto · opcional
    Aberto a toda a comunidade. Se ficar vazio, o site usa o correio.
  - **Repositório do site** — texto curto · opcional

### Personalizar os cartões fixos

**Onde aparece:** em todas as páginas

**Tem hoje:** 2 itens

**Ficheiro:** `content/cartoes.json`

- **Cartões** — lista · opcional
  Avançado. Permite mudar o texto ou a imagem de um cartão fixo do site.
  - **Identificador do cartão** — texto curto · obrigatório
    O valor de data-card no HTML.
  - **Título** — texto curto · opcional
  - **Texto** — texto longo · opcional
  - **Ligação** — texto curto · opcional
  - **Imagem** — imagem · opcional
    Opcional. Exportar até 300 KB.
  - **Descrição da imagem (acessibilidade)** — texto curto · opcional
    O que se vê na imagem, para quem não a vê.

### Ligações da equipa (página da equipa)

**Onde aparece:** em todas as páginas

**Ficheiro:** `content/areaTrabalho.json`

- **Área de trabalho** — grupo · obrigatório
  - **Ligações** — lista · obrigatório
    - **Nome** — texto curto · obrigatório
    - **Ligação** — texto curto · opcional


## Sem efeito no site — a decidir

*Estas fichas gravam, mas nada delas aparece no site: o motor não as lê, ou não há página com o contentor onde apareceriam. Ficam aqui, à parte, para não se editarem por engano. A decidir uma a uma: ligar ao site ou retirar.*

### Ferramentas

> ⚠️ **Este formulário não muda nada no site neste momento.** Ou o motor não
> lê o ficheiro, ou não há página com o contentor onde o conteúdo apareceria.
> Grava sem dar erro, e não se vê. Está à espera de decisão: ligar ou retirar.

**Tem hoje:** 0 itens

**Ficheiro:** `content/ferramentas.json`

- **Ferramentas** — lista · obrigatório
  Ferramentas úteis, explicadas: o que é, para que serve e quando usar.
  - **Nome** — texto curto · obrigatório
  - **O que é** — texto longo · opcional
  - **Para que serve** — texto longo · opcional
  - **Quando usar** — texto longo · opcional
  - **Tarefa** — escolha · opcional
  - **Endereço (URL)** — texto curto · opcional
  - **Ícone** — texto curto · opcional
  - **Mostrar nos destaques** — sim/não · opcional
  - **Logótipo da plataforma** — imagem · opcional
    Exportar até 300 KB. O painel escreve o caminho sozinho.
  - **Descrição da imagem (acessibilidade)** — texto curto · opcional
    O que se vê na imagem, para quem não a vê.

### Catálogo · Cinco passos do tutorial

> ⚠️ **Este formulário não muda nada no site neste momento.** Ou o motor não
> lê o ficheiro, ou não há página com o contentor onde o conteúdo apareceria.
> Grava sem dar erro, e não se vê. Está à espera de decisão: ligar ou retirar.

**Tem hoje:** 5 itens

**Ficheiro:** `content/passosCatalogo.json`

- **Passos** — lista · obrigatório
  - **Número** — texto curto · obrigatório
  - **Título** — texto curto · obrigatório
  - **Texto** — texto longo · obrigatório
  - **Ilustração** — imagem · opcional
    Opcional. Exportar até 300 KB.
  - **Descrição da imagem (acessibilidade)** — texto curto · opcional

### Catálogo · Campos de pesquisa

> ⚠️ **Este formulário não muda nada no site neste momento.** Ou o motor não
> lê o ficheiro, ou não há página com o contentor onde o conteúdo apareceria.
> Grava sem dar erro, e não se vê. Está à espera de decisão: ligar ou retirar.

**Tem hoje:** 7 itens

**Ficheiro:** `content/etiquetasOpac.json`

- **Campos** — lista · obrigatório
  Título, Autor, Assunto…

### Vídeos (nenhuma página tem o contentor #videos)

> ⚠️ **Este formulário não muda nada no site neste momento.** Ou o motor não
> lê o ficheiro, ou não há página com o contentor onde o conteúdo apareceria.
> Grava sem dar erro, e não se vê. Está à espera de decisão: ligar ou retirar.

**Tem hoje:** 0 itens

**Ficheiro:** `content/videos.json`

- **Vídeos** — lista · obrigatório
  Vídeos do YouTube. Basta colar o endereço do vídeo.
  - **Título** — texto curto · obrigatório
  - **Descrição breve** — texto longo · opcional
  - **Endereço do vídeo** — texto curto · obrigatório
    Colar o endereço do YouTube tal como aparece na barra do browser.
  - **Data** — texto curto · opcional
    Ex.: out 2026
  - **Destacar em «O que a Biblioteca está a destacar»** — sim/não · opcional · por omissão: `False`
    Aparece na montra da página Ler. Poucos e escolhidos.
  - **Miniatura (opcional)** — imagem · opcional
  - **Porque é que a Biblioteca recomenda isto?** — texto longo · opcional
  - **Para quem** — texto curto · opcional
  - **Posição** — número · opcional
    Número. Menor aparece primeiro; em branco vai para o fim.
  - **Estado** — escolha · opcional · por omissão: `publicado`
    Em rascunho fica escrito mas não aparece no site.
