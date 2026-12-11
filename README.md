# Ateliê de Páginas — protótipo inicial

Este é o primeiro protótipo estático da biblioteca de livros interativos.

## O que já funciona
- Página inicial responsiva.
- Catálogo demonstrativo com filtros por categoria.
- Janela de leitura demonstrativa para “No meu ritmo”.
- Campo de texto que salva a resposta no `localStorage` do navegador.
- Seção de apoio voluntário de R$ 2 (o link ainda precisa ser configurado).

## Antes de publicar
1. Escolha o nome definitivo da plataforma (o nome “Ateliê de Páginas” é provisório).
2. No `index.html`, encontre `id="donateLink"` e substitua o `href="#"` pelo seu link de doação de R$ 2.
3. Revise os títulos e descrições dos livros do catálogo.

## Publicar no GitHub Pages
1. Crie um repositório público novo na conta `SSF264`, por exemplo `biblioteca-interativa`.
2. Envie o arquivo `index.html` para a raiz do repositório.
3. Abra **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/(root)`, depois salve.
6. Aguarde o GitHub Pages publicar o site.

O endereço esperado será `https://ssf264.github.io/atelie-de-paginas/` se o repositório tiver esse nome.

## Importante sobre salvamento
Nesta demonstração, as respostas são salvas apenas no navegador da própria pessoa. Elas não ficam em uma conta, não sincronizam entre dispositivos e podem ser apagadas se os dados do navegador forem removidos. Para uma biblioteca pública com contas e salvamento online privado, será necessário integrar um serviço de autenticação e banco de dados numa etapa posterior.
