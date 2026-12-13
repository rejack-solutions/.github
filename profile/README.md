<p align="center">
  <img src="assets/rejack-solutions.png" alt="REJACK Solutions: o símbolo de três anéis entrelaçados e o nome da empresa" width="100%">
</p>

<p align="center">
  <strong>Produtos de reserva que mostram o lugar exato, em tempo real.</strong><br>
  <em>Três anéis, três sócios. Tire qualquer um e os outros dois se soltam.</em>
</p>

<p align="center">
  <img alt="Sede: Porto Alegre" src="https://img.shields.io/badge/sede-Porto%20Alegre-111111">
  <img alt="Fundada em 2026" src="https://img.shields.io/badge/desde-2026-111111">
  <img alt="Dois MVPs no ar" src="https://img.shields.io/badge/produtos-2%20MVPs%20no%20ar-2E7D32">
</p>

---

## Quem somos

A REJACK Solutions é uma startup de Porto Alegre que cria plataformas de reserva com **planta interativa**: em vez de escolher um horário numa lista, a pessoa vê o lugar no mapa, escolhe a mesa ou a quadra exata e recebe a confirmação na hora. Do outro lado, o estabelecimento ganha um portal para montar a planta, acompanhar a agenda do dia e entender os seus números.

## Nossos produtos

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>01 · MesaLivre</h3>
      <p><strong>Reserva de mesas em restaurantes.</strong> Uma plataforma única que conecta clientes e restaurantes, com disponibilidade em tempo real. O cliente escolhe a mesa exata na planta do salão e recebe um voucher com QR code. A casa ganha um portal com a agenda, o salão, a equipe e os números.</p>
      <p>
        <img alt="MVP no ar" src="https://img.shields.io/badge/MVP-no%20ar-2E7D32">
        <img alt="Piloto em Porto Alegre" src="https://img.shields.io/badge/piloto-Porto%20Alegre-3E2723">
      </p>
      <p>🌐 <a href="https://mesalivre-web.vercel.app">Versão web</a> · 📱 <a href="https://mesalivre-mobile.vercel.app">Versão para celular</a></p>
      <p><code>mesa-livre-frontend</code> · <code>mesa-livre-backend</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>02 · Reservaki</h3>
      <p><strong>Reserva de quadras esportivas.</strong> Beach tennis, futevôlei, society, padel, tênis e mais. O jogador escolhe a quadra na planta da arena e reserva na hora. Durante o jogo, marca o lance pelo app e a câmera da quadra manda o vídeo. O perfil mostra onde ele mais joga.</p>
      <p>
        <img alt="MVP no ar" src="https://img.shields.io/badge/MVP-no%20ar-2E7D32">
        <img alt="Vídeos dos lances" src="https://img.shields.io/badge/novo-v%C3%ADdeos%20dos%20lances-C2185B">
      </p>
      <p>🌐 <a href="https://reservaki-web.vercel.app">Versão web</a> · 📱 <a href="https://reservaki-mobile.vercel.app">Versão para celular</a></p>
      <p><code>reservaki-frontend</code> · <code>reservaki-backend</code></p>
    </td>
  </tr>
</table>

<sub>Endereços provisórios na Vercel, até termos domínio próprio.</sub>

## O que os dois têm em comum

| | |
|---|---|
| 🗺️ **Planta interativa** | O lugar exato num mapa 2D, por ambiente, com o status mudando ao vivo. |
| ⚡ **Reserva instantânea** | Confirmada na hora, com voucher e QR code. Sem ligação, sem espera. |
| 🔒 **Sem reserva duplicada** | A garantia fica no banco de dados, não só na tela. |
| 🧑‍💼 **Portal do parceiro** | Agenda do dia com check-in, equipe com papéis e a área de administração com PIN. |
| 🔗 **Link para as redes** | Cada casa ou arena tem o seu link de reserva para o Instagram e o Google. |

## Como construímos

| Camada | Tecnologia |
|---|---|
| App (web e celular) | Expo, React Native, TypeScript, expo-router, React Query |
| API | Python, FastAPI, SQLAlchemy assíncrono, Alembic, JWT, WebSocket |
| Dados | PostgreSQL no Supabase |
| Publicação | Render (API) e Vercel (versão web e versão para celular), pelo GitHub Actions |

**Fluxo de trabalho:** só existem as branches `main` (produção), `dev` (integração) e uma por sócio (`dev-jadson`, `dev-redivo` e `dev-fleck`). Cada um trabalha na sua, abre PR para a `dev`, e a `dev` vai para a `main` num PR de release. O guia completo está no [`CONTRIBUTING.md`](https://github.com/rejack-solutions/.github/blob/main/CONTRIBUTING.md). App e API sobem juntos, com a mesma versão (SemVer).

## Repositórios

| Repositório | Produto | O que tem |
|---|---|---|
| [`mesa-livre-frontend`](https://github.com/rejack-solutions/mesa-livre-frontend) | MesaLivre | App do cliente e portal do restaurante |
| [`mesa-livre-backend`](https://github.com/rejack-solutions/mesa-livre-backend) | MesaLivre | API, regras de negócio e banco |
| [`reservaki-frontend`](https://github.com/rejack-solutions/reservaki-frontend) | Reservaki | App do jogador e portal da arena |
| [`reservaki-backend`](https://github.com/rejack-solutions/reservaki-backend) | Reservaki | API, vídeos dos lances e banco |
| [`.github`](https://github.com/rejack-solutions/.github) | REJACK | Este perfil da organização |

## Sócios

<table>
  <tr>
    <td align="center"><a href="https://github.com/Pedro-Redivo"><img src="https://github.com/Pedro-Redivo.png" width="72" alt=""><br><strong>Pedro Redivo</strong></a></td>
    <td align="center"><a href="https://github.com/JadsonRocha"><img src="https://github.com/JadsonRocha.png" width="72" alt=""><br><strong>Jadson Rocha</strong></a></td>
    <td align="center"><a href="https://github.com/Pedro-Fleck"><img src="https://github.com/Pedro-Fleck.png" width="72" alt=""><br><strong>Pedro Fleck</strong></a></td>
  </tr>
</table>

**RE**divo + **JA**dson + Fle**CK** = **REJACK**. O nome junta um pedaço de cada sócio.

## Fale com a gente

Quer levar o MesaLivre para o seu restaurante ou o Reservaki para a sua arena? Escreva para **[mesalivre2026@gmail.com](mailto:mesalivre2026@gmail.com)**.

<p align="center"><sub>REJACK Solutions · Porto Alegre · 2026</sub></p>
