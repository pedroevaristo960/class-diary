# Desenvolvimento

## Requisitos

- Node.js compatível com as dependências do projeto
- npm
- Windows para empacotar o instalador NSIS

## Instalação

```bash
npm install
```

## Desenvolvimento desktop

```bash
npm run dev:watch
```

Para uma execução direta baseada na build Electron existente:

```bash
npm run dev
```

## Verificações

```bash
npm test
npm run lint
npm run build
```

## Build e distribuição

```bash
npm run build:react
npm run build:electron
npm run pack
npm run dist
```

- `dist-react/`: artefactos da interface React.
- `dist-electron/`: artefactos do processo principal e preload.
- `release/`: instalador e ficheiros de distribuição gerados pelo electron-builder.

## Dados locais

A aplicação utiliza SQLite. Os dados de execução não devem ser incluídos no
repositório. Testes que usam SQLite devem preferir bases em memória.

## Segurança

- Mantenha `nodeIntegration` desativado no BrowserWindow.
- Exponha funcionalidades através do preload e do IPC.
- Não envie dados reais de estudantes em exemplos, capturas ou logs.
