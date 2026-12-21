# Ignite Teams (`teams`)

App mobile de estudo (Rocketseat Ignite) para organizar turmas e jogadores:
criar grupos, adicionar/remover pessoas e separar os jogadores em dois times.
Os dados ficam salvos localmente no aparelho (AsyncStorage), sem backend.

## Stack

- Expo SDK 58 / React Native 0.88 / React 19 / TypeScript 5.9
- React Navigation 7 (native-stack)
- styled-components 6 (tema em `src/theme`)
- AsyncStorage 2 (`@react-native-async-storage/async-storage`)
- phosphor-react-native 3, `@expo/vector-icons`, fonte Roboto (`@expo-google-fonts/roboto`)
- Aliases de import (`@components`, `@screens`, `@storage`, `@utils`, `@assets`)
  via `babel-plugin-module-resolver` + `paths` no `tsconfig.json`

## Como rodar

Pré-requisitos: Node.js atual (validado com Node 24) e o app Expo Go ou um
emulador Android/iOS.

```bash
npm install
npm start          # abre o Metro/Expo; leia o QR code com o Expo Go
npm run android    # ou: npm run ios / npm run web
```

## Scripts

| Script | O que faz |
| --- | --- |
| `npm start` | Inicia o servidor de desenvolvimento do Expo |
| `npm run android` / `ios` / `web` | Inicia já mirando a plataforma |
| `npm run typecheck` | `tsc --noEmit` (checagem de tipos) |

## Estrutura

```
App.tsx                  # entrada: fontes, ThemeProvider e rotas
src/
  routes/                # navegação (Groups → NewGroup / Players)
  screens/               # Groups, NewGroup, Players
  components/            # Button, Header, Filter, GroupCard, PlayerCard, Input...
  storage/               # persistência local: group/ e player/ (AsyncStorage)
  theme/                 # cores, fontes e tamanhos (styled-components)
  utils/                 # AppError e utilitários
  @types/                # tipos de navegação, PNG e tema do styled-components
  assets/                # imagens
```

## Status

Projeto de estudo, atualizado em 2026-12-21: dependências migradas do
Expo SDK 46 para o SDK 58 (React Native 0.88, React 19, Navigation 7,
styled-components 6), com ajustes de tipagem decorrentes da migração.
Validado localmente com `npm run typecheck` e
`npx expo export --platform android` (bundle gerado sem erros).
O lockfile atual é o `package-lock.json` (npm); o antigo `yarn.lock` foi
removido. Sem testes automatizados neste repo.
