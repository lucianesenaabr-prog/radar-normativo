# Radar Normativo

Pré-triagem de normativos direto no navegador: localiza obrigações, vedações, prazos e datas de vigência, sugere a área responsável e exporta uma planilha para revisão.

> Protótipo independente, sem vínculo com o Banco Central ou outros órgãos oficiais.

## O que faz

- **Analisar:** lê um PDF (ou texto colado), separa por artigo, parágrafo e inciso e monta uma tabela editável com exportação em CSV.
- **Vigência:** usa a data indicada na redação do dispositivo ou a cláusula "entra em vigor" da norma, inclusive datas diferentes por artigo e prazos contados da publicação.
- **Texto revogado:** por padrão, ignora trechos riscados no PDF.
- **Comparar versões:** mostra artigos incluídos, alterados, renumerados e removidos, com uma coluna "O que alterar" (sugestão automática, editável) e exportação em CSV.
- **Buscar:** encontra dispositivos por palavras, com artigo e página.

## Como funciona

Regras de texto em JavaScript, sem IA e sem servidor próprio. O arquivo é processado no navegador. A página carrega o leitor de PDF (PDF.js) do cdnjs e as fontes do Google Fonts, por isso precisa de internet.

## Limitações

- Pode deixar passar obrigações escritas de outra forma ou marcar trechos indevidos.
- A área, a criticidade e o "como fazer" são sugestões por palavras-chave.
- A coluna da política interna mede termos em comum, não comprova cobertura.
- PDF escaneado precisa de OCR antes. Tabelas, anexos e textos em duas colunas podem sair desorganizados.
- Datas calculadas a partir da publicação são estimativas. Alterações de vigência feitas por outra norma podem não aparecer no texto.
- A detecção de texto riscado é visual e pode errar. Em textos consolidados, revise com atenção.

Valide sempre no texto oficial.

## Publicar no GitHub Pages

1. Crie um repositório **público** chamado `radar-normativo`.
2. Em **Add file > Upload files**, envie `index.html`, `capa.png` e `README.md`.
3. Em **Settings > Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Aguarde alguns minutos e abra `https://SEU-USUARIO.github.io/radar-normativo/`.

Antes de enviar, edite no `index.html`:

- `SEU-USUARIO` (duas linhas no topo), para a imagem aparecer ao compartilhar o link.
- `AUTOR` e `LINKEDIN` (início do script), para assinar a página.
