# Ranking Devs

Ranking público, grátis e semanal de ferramentas e SaaS feitos por devs — recriação feita pelo Muse a pedido de Wemerson Miranda Sousa, com arte própria em aquarela grega (terraço, pódio de mármore, tronos) e os dados iniciais dos produtos da Alpha Sistemas.

## Como rodar

É um site estático de arquivo único: todos os estilos, scripts e imagens estão embutidos no `index.html`.

```bash
git clone https://github.com/wemersonmirandasousa/ranking-devs.git
cd ranking-devs
# abra o index.html no navegador, ou sirva a pasta:
python3 -m http.server 8000
```

## O que funciona

- Hero sobre pintura contínua (céu → terraço), com palavra digitada (typewriter) e cursor piscando
- Pódio da semana ao vivo, com flip clock em 4 plaquetas contando até a próxima segunda 00:00 (America/Sao_Paulo) e cartão de holofote rotativo
- Ranking com 24 projetos: abas Semana/Impulsionados, filtros por categoria em colunas gregas, 18 por página com paginação
- Pontos = cliques × 1 + curtidas × 3 + comentários × 2 (artigo no Ateneu = +1)
- Curtir, visitar e impulsionar reordenam o ranking na sessão; bolhas de pontos ao interagir
- Ficha do projeto em diálogo (`?p=<slug>`), com compartilhar (?via=whatsapp/x/linkedin), contato de parceria e comentários de até 280 caracteres
- Cadastro de projeto em 3 passos, que publica direto no ranking da sessão
- Seções Ateneu, Mercado, Patrocínio e Hall da Fama

Estado é apenas da sessão do navegador (sem backend): recarregar a página restaura os dados iniciais.
