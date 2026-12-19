<p align="center">
  <img src="image.png" alt="maddu-pkg" width="600" />
</p>

<h1 align="center">🐾 maddu-pkg</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Solus-Linux-5294E2?style=flat-square&logo=solus&logoColor=white" />
  <img src="https://img.shields.io/badge/Idioma-Portugu%C3%AAs-009C3B?style=flat-square" />
  <img src="https://img.shields.io/badge/Instalador-AppImage-242932?style=flat-square" />
</p>

A **maddu** é um gerenciador de pacotes para o **Solus Linux**, feito para deixar o terminal mais simples e mais divertido. Por baixo, ela usa as ferramentas oficiais do sistema (`eopkg`, `Flatpak` e `Snap`), mas com comandos próprios, em português, e uma personalidade bem alegre.

---

## ✨ O que ela faz

- **Busca em todas as fontes de uma vez:** procura nos repositórios do Solus, no Flatpak e no Snap, e você escolhe qual instalar.
- **Atualiza tudo com um comando:** atualiza o sistema, Flatpaks, Snaps e AppImages juntos (ou só uma fonte específica).
- **Instala AppImages direitinho:** guarda o app numa pasta organizada e cria o ícone na gaveta de aplicativos e na área de trabalho.
- **Converte pacotes de outras distros:** transforma pacotes `.deb`, `.rpm` e do Arch em AppImage, sem mexer nos arquivos do sistema, e pergunta se você quer instalar.
- **Cuida do sistema:** check-up completo, limpeza de cache/sobras, histórico de operações e opção de desfazer a última ação.
- **Facilita formatar o PC:** exporta a lista de todos os seus apps e reinstala tudo de uma vez depois.
- **Personalidade no terminal:** barra de progresso estilo Pac-Man, mascotes dançando (Tux, cachorro, gatinho e tema do Brasil com a bandeira do seu estado) e falas aleatórias.

---

## 🛠️ Comandos principais

| Comando | O que faz |
| :--- | :--- |
| `maddu -p <app>` | Busca e instala apps (Solus, Flatpak e Snap) |
| `maddu -a` | Atualiza tudo (sistema, Flatpak, Snap e AppImage) |
| `maddu -a -flatpak` | Atualiza apenas uma fonte específica |
| `maddu jackpot <app.AppImage>` | Instala e integra um AppImage ao sistema |
| `maddu -b <pacote>` | Converte `.deb`, `.rpm` ou pacote Arch em AppImage |
| `maddu -doutor` | Faz um check-up no sistema |
| `maddu -limpar` | Limpa arquivos desnecessários |
| `maddu -exportar` / `maddu -importar` | Salva e restaura sua lista de aplicativos |
| `maddu -falas` | Exibe falas aleatórias da maddu |
| `maddu -fim` | Desinstala a maddu do sistema |

---

## 📦 Instalação

1. Baixe o **`Instalar-maddu.AppImage`** na página de [Releases](https://github.com/Mendes-Cejota/maddu-pkg/releases/latest).
2. Clique com o botão direito no arquivo → **Propriedades** → marque **"Executável como programa"**.
3. Dê dois cliques no arquivo. Ele vai abrir o terminal, pedir sua senha uma vez e instalar tudo — sem precisar de internet.

### Desinstalação
```bash
maddu -fim
