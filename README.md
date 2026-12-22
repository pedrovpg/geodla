# Geoprocessamento ambiental

Aplicação web em um único arquivo (`index.html`) que cruza a ADA com APP, nascentes, rios, área inundável, sítios arqueológicos, vegetação e solos de Boa Vista (RR). Todo o processamento roda no navegador: nenhum dado enviado fica no servidor.

## Publicar no GitHub Pages
1. Crie um repositório e envie estes arquivos para a branch `main`.
2. Em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. O app abre em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Bases embutidas
APP e nascentes (Boa Vista), sítios arqueológicos (IPHAN, fev/2026, recorte RR), rios simples e duplos, área inundável 2011, vegetação e solos IBGE (recorte de Boa Vista, geometria simplificada em cerca de 3 m).
As bases são ferramentas de triagem; para laudos e licenciamento, confira nas fontes originais.

## Uso
Informe a ADA (desenho ou arquivo ZIP/KML/GeoJSON), execute a análise e exporte o relatório em PDF ou o GeoJSON.
