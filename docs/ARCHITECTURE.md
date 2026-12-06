# Arquitetura

## Visão geral

O Class Diary é uma aplicação desktop baseada em Electron, React e TypeScript.
Os dados são armazenados localmente numa base SQLite.

```text
Interface React
    |
    | API de preload / IPC
    v
Processo principal Electron
    |
    | Serviços
    v
Repositórios
    |
    v
SQLite local
```

## Processos Electron

- `src/main/main.ts`: ciclo de vida, janela, inicialização da base e ligação dos serviços.
- `src/main/ipc/`: canais e handlers de comunicação entre processos.
- `src/preload/preload.ts`: bridge seguro para a interface React.
- `src/electron/`: configuração adicional do desktop.

## Interface

- `src/ui/App.tsx`: composição da aplicação.
- `src/ui/components/`: vistas e componentes reutilizáveis.
- `src/ui/hooks/`: estado e integrações da interface.
- `src/ui/api/`: cliente IPC.
- `src/ui/storage.ts`: integração local da interface.

## Regras de negócio

Os serviços em `src/main/services/` implementam validações e operações de
negócio para turmas, alunos, presenças, avaliações, participação e disciplina.

## Base de dados

- `src/main/database/connection.ts`: criação e configuração da ligação SQLite.
- `src/main/database/migrations/`: esquema e dados iniciais.
- `src/main/database/repositories/`: acesso estruturado aos dados.

O ficheiro padrão é armazenado no diretório de dados da aplicação, em
`database/class-diary.sqlite`. Logs e cópias de segurança são geridos pelo
processo principal.
