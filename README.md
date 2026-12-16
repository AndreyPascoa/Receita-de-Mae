# Receita de Mãe

Aplicativo de receitas em React Native, Expo e TypeScript. O projeto está no começo: a interface da tela inicial e a navegação estão prontas, e os dados ainda são de exemplo.

## O que já existe

- Abertura com vídeo antes da tela inicial
- Tela inicial com campo de busca, categorias (Carnes, Aves, Peixes e Vegetariano) e as seções Destaques e Mais Recentes
- Cards de receita com os ícones das categorias e os botões de salvar e curtir
- Barra de navegação entre Home, Favorites e Profile
- Cores centralizadas em `src/constants/Color.ts`, com paletas clara e escura

## O que falta

- Fazer a busca e as categorias filtrarem as receitas
- Dar função aos botões de salvar e curtir
- Criar o conteúdo das telas Favorites e Profile
- Trocar as receitas de exemplo pelos dados de uma API (o cliente Axios está em `src/utils/api/connection.ts`, ainda sem uso)
- Ativar o tema escuro, hoje travado no claro pelo `app.json`

## Tecnologias

- React Native 0.81 e React 19
- Expo SDK 54
- TypeScript
- React Navigation
- Axios
- Lucide (ícones)

## Como rodar

Você precisa do Node.js 20.19 ou mais recente e de um celular com o Expo Go compatível com o SDK 54, ou de um emulador.

```bash
git clone https://github.com/AndreyPascoa/Receita-de-Mae.git
cd Receita-de-Mae
npm ci
npm start
```

Leia o QR code com o celular ou aperte `a` no terminal para abrir no emulador Android.

## Estrutura

```
App.tsx          fontes, abertura e rotas
src/
  components/    busca, filtro, card, seção, divisor e barra de navegação
  constants/     cores dos temas
  hooks/         useThemeColor, que escolhe a cor conforme o tema
  layout/        estrutura comum às telas
  screens/       Home, Favorites e Profile
  services/      vídeo de abertura
  types/         tipos das rotas e dos componentes
  utils/api/     cliente HTTP
```
