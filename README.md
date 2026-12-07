# Organiza Rachão

<img src="icon.svg" alt="Ícone do Organiza Rachão" width="72">

PWA para organizar a pelada de fim de semana: sorteio de times, cronômetro e placar. Sem briga.

**Usar o app:** https://guilhermegoncalvescds.github.io/

## O que ele faz

- Mantém várias peladas separadas, cada uma com seus jogadores e regras.
- Cadastra jogadores um a um ou colando uma lista de nomes.
- Marca quem veio hoje e sorteia os times com nomes ou só pelas cores.
- Calcula automaticamente quantos times são necessários a partir das pessoas presentes e dos jogadores por time; se não fechar, o último time fica com menos jogadores.
- Permite configurar tempo, limite de gols, vitórias seguidas e regra de empate.
- Controla a partida com cronômetro, placar, desfazer gol, fila e próxima partida.
- Mostra classificação, resumo do jogo para compartilhar e histórico das peladas encerradas.
- Faz backup dos dados em arquivo e carrega esse backup depois.
- Funciona offline depois da primeira abertura e pode ser instalado como app no celular.

## Como usar

1. Crie uma pelada e cadastre os jogadores.
2. Marque quem veio hoje.
3. Ajuste as regras e faça o sorteio.
4. Comece a primeira partida e marque os gols no placar.
5. Ao encerrar, confira a classificação e compartilhe o resumo.

## Privacidade e dados

O Organiza Rachão não pede conta e não envia os dados para um servidor. Jogadores, regras, jogo em andamento e histórico ficam no armazenamento local do navegador, no próprio aparelho.

O backup é um arquivo gerado pelo usuário; quem recebe esse arquivo pode carregar os dados nele contidos. Veja a [política de privacidade](privacidade.html).

## Tecnologia

- HTML, CSS e JavaScript puro, sem etapa de build.
- PWA com manifesto e service worker para uso offline.
- Publicado com GitHub Pages.
- `core.js` concentra as regras de sorteio e partida; `app.js` cuida da interface e do estado.

## Rodar localmente

Sirva a pasta por HTTP para o service worker funcionar:

```bash
python3 -m http.server 8000
```

Depois abra `http://localhost:8000`.

## Estrutura

- `index.html` — entrada do app
- `app.js` — interface, estado e persistência local
- `core.js` — regras de sorteio, partida e classificação
- `app.css` — estilos
- `manifest.webmanifest` — dados de instalação do PWA
- `sw.js` — cache offline
- `privacidade.html` — política de privacidade
