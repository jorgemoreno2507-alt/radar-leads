# RADAR LEADS

Encontra oportunidades comerciais: pesquisa estabelecimentos numa cidade e identifica os que **não têm website registado** nas fontes consultadas (OpenStreetMap), com filtros para telefone e redes sociais.

Sem dados fictícios: tudo o que aparece vem em tempo real das APIs públicas Nominatim e Overpass (OpenStreetMap). O que a fonte não tem é mostrado como «não disponível».

## Como usar

1. Abre `index.html` no navegador (basta duplo clique — não precisa de servidor, nem instalação, nem contas).
2. Escolhe a categoria do negócio (clínicas dentárias, farmácias, restaurantes, … ou uma tag OpenStreetMap personalizada) e a cidade.
3. Activa os filtros: **Sem website registado**, **Com telefone**, **Com redes sociais**.
4. Clica **Pesquisar estabelecimentos** e exporta os resultados em **CSV** se quiseres.

Também podes publicar o site gratuitamente com GitHub Pages: `Settings → Pages → Deploy from branch → main → /(root)`.

## Fontes de dados

- [Nominatim](https://nominatim.openstreetmap.org/) — geocodificação da cidade.
- [Overpass API](https://overpass-api.de/) — estabelecimentos e atributos (telefone, website, redes sociais).

Dados © [colaboradores do OpenStreetMap](https://www.openstreetmap.org/copyright), licença ODbL.

## Limitações honestas

- «Sem website registado» = sem website encontrado no OpenStreetMap na data da consulta; não garante que não exista.
- A cobertura do OpenStreetMap varia muito por cidade; zonas com pouca edição mostram poucos resultados.
- Campos em falta na fonte são sempre mostrados como «não disponível», nunca preenchidos por inferência.
