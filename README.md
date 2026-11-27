# Rede — diagnóstico de internet móvel

App web de um arquivo só, feito para abrir no celular e descobrir por que a internet está "engasgando".
No ar em **https://rede.javaijafoi.dev**.

## O que faz
- **Testar agora** (~20 s, ~2 MB): latência, jitter e perda em 3 servidores, download, upload, tempo de DNS, operadora/rede e tipo de conexão (quando o navegador informa). Termina com veredito em português e dicas.
- **Monitorar engasgos** (2, 5 ou 10 min, ~0,3 MB em 5 min): um ping por segundo com gráfico ao vivo e lista dos horários das travadas.
- **O que dá para fazer agora**: traduz os números em WhatsApp, navegação, vídeo, chamada e jogos.
- **Seus últimos testes**: histórico local (localStorage) para ver se melhorou ou piorou.
- **Copiar resultado**: texto pronto para mandar à operadora.

## Como funciona
100% no navegador, sem servidor próprio e sem gravar nada. Os testes falam com servidores públicos da Cloudflare (speed.cloudflare.com, 1.1.1.1, DNS sobre HTTPS) e do Google. A latência é medida com `fetch` em modo `no-cors`; o DNS, via DNS sobre HTTPS, aproxima o tempo de resolução (o navegador não expõe o DNS puro).

## Desenvolvimento
Abra `index.html` direto no navegador. Sem build.
