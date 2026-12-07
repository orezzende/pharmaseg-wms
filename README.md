# PharmaSeg · Controle de Segregado Farmacêutico

Sistema web de controle de estoque segregado farmacêutico, com rastreabilidade por pallet, lote e nota fiscal. Roda direto no navegador, sem servidor.

**Demonstração:** https://orezzende.github.io/pharmaseg-wms/ (acesso rápido na tela de login: `SUP01` ou `OP01`)

## O que faz
- Operação por etiqueta QR Code (leitura por câmera ou digitação), com normalização automática do código
- Botões separados para **retirar** (coleta), **adicionar** (chegada de materiais) e **transferir** (juntar pallets)
- Perfis Supervisor e Operador, com aprovação de divergências pelo supervisor
- Inventário, busca avançada, mapa esquemático do armazém, dashboard e KPIs
- Trilha de auditoria de todas as movimentações
- Importação das planilhas **BANCO ID** e **CONFERENTES** no formato extraído do SAP
- Backup e restauração em `.xlsx`
- Salvamento automático no navegador (IndexedDB), com opção de pasta para atualizar o Excel

## Tecnologias
HTML, CSS, JavaScript, IndexedDB, SheetJS, QR Code.

## Como usar
Abra o `index.html` no navegador ou acesse a demonstração. Os dados ficam salvos no próprio navegador; os dados exibidos na demonstração são fictícios.

## Autor
Daniel Rezende · [GitHub](https://github.com/orezzende)
