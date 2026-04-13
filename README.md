# TikScan — Sua Cópia Local

## Arquivos incluídos

| Arquivo | Descrição |
|---|---|
| `index.html` | Painel principal do TikScan (abrir no navegador) |
| `overlay-gifts.html` | Overlay de ranking de doadores para OBS |
| `overlay-stats.html` | Overlay de stats em tempo real para OBS |

## Como usar

### 1. Painel principal
Abra `index.html` em qualquer navegador moderno (Chrome recomendado).
- Clique em **"Conectar Live"** e insira seu @ do TikTok
- O sistema entra em modo demo com dados simulados
- Navegue entre Dashboard, Overlays OBS e Rankings

### 2. Overlays no OBS Studio
1. Abra o OBS Studio
2. Adicione uma fonte → **Browser**
3. Marque "Arquivo local" e selecione o arquivo `.html` desejado
4. Tamanho recomendado: `320 × 280` para rankings, `300 × 200` para stats

### 3. Overlays no TikTok Live Studio
1. Adicione uma **Link Source**
2. Cole o caminho do arquivo: `file:///C:/caminho/para/overlay-gifts.html`

## Personalização

Para conectar com uma live real, você precisará de uma biblioteca
como `TikTok-Live-Connector` (Node.js) que captura os eventos da live
e alimenta os dados no painel via WebSocket.

Projeto: https://github.com/zerodytrash/TikTok-Live-Connector
