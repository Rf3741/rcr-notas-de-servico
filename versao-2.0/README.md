# Versão 2.0 (corrigida)

Build web da versão 2.0 do app, tirado do APK instalado no celular (`io.ionic.starter`, versionName 2.0, 20/02/2026).
O código-fonte TypeScript dessa versão não estava no repositório; aqui está só o build compilado.

## Correção aplicada

Na aba **Nota**, o botão "Adicionar" em "Serviços a Executar" não abria o formulário.
O template testava `mostrarFormServico && !servicoEmEdicao`, mas `servicoEmEdicao` vale `-1` quando
nada está em edição, e `!(-1)` é `false`. Corrigido para `servicoEmEdicao < 0` em `www/8199.*.js`.

## Rodar

    npx serve -s versao-2.0/www -l 4200

## Campo de Observações

Novo card "Observações" na aba Nota, depois da Forma de Pagamento (campo `observacoes` no formulário e na nota).
O texto sai no PDF logo abaixo da Forma de Pagamento, tanto no PDF do navegador (pdfmake) quanto no do celular (pdf-lib).

## Data com um dia a menos no PDF

`formatarData` fazia `new Date("2026-12-16")`, que o JS lê como meia-noite UTC; no fuso de Brasília isso vira 15/12.
Agora datas no formato `AAAA-MM-DD` são montadas direto como `DD/MM/AAAA`, sem passar por fuso.

## Datas em dd/mm/aaaa e número da nota numa linha

- Os campos Entrada/Retirada deixaram de ser `type="date"` (que segue o idioma do navegador e aparecia como mm/dd/aaaa)
  e viraram texto com máscara: digitando só números (16122026) as barras entram sozinhas (16/12/2026).
- Notas novas já começam com a data de hoje em dd/mm/aaaa (antes usava `toISOString`, em UTC, que depois das 21h dava o dia seguinte).
- Notas antigas com data AAAA-MM-DD são convertidas ao carregar.
- No PDF, o "Nº" da nota não quebra mais em duas linhas.
