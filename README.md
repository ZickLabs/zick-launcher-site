<p align="center">
  <img src="assets/img/logo-640.png" width="150" alt="Zick Launcher">
</p>

<h1 align="center">Zick Launcher</h1>

<p align="center">
  <strong>Launcher de Minecraft para Windows com instâncias, mods, skins em 3D e Fabric, Forge, NeoForge e Quilt.</strong><br>
  Roxo, leve e feito para jogar.
</p>

<p align="center">
  <a href="https://zicklabs.github.io/zick-launcher-site/"><img src="https://img.shields.io/badge/site-oficial-a855f7?style=flat-square" alt="Site oficial"></a>
  <a href="https://github.com/ZickLabs/zick-launcher"><img src="https://img.shields.io/badge/GitHub-ZickLabs%2Fzick--launcher-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 e 11">
  <img src="https://img.shields.io/badge/licen%C3%A7a-MIT-8b5cf6?style=flat-square" alt="Licença MIT">
</p>

---

## ✅ Versão 2.0.0 disponível

O **Zick Launcher** é a nova geração do SamuLauncher. A versão estável **2.0.0** está publicada e pode ser baixada direto do site oficial ou das Releases no GitHub.

- **Baixar:** [site oficial](https://zicklabs.github.io/zick-launcher-site/#download) · [instalador no GitHub](https://github.com/ZickLabs/zick-launcher/releases/tag/v2.0.0)
- O instalador é leve: o Minecraft, as bibliotecas e o Java são baixados no primeiro uso.
- Quem já usava o SamuLauncher tem as instâncias, contas, skins e versões migradas automaticamente.

## ✨ O que é o Zick Launcher

Um launcher de Minecraft feito para deixar tudo em um só lugar: versões do jogo, mod loaders, mods, skins e contas. Você escolhe o que quer jogar e o launcher cuida do resto — inclusive de baixar o Java e o Minecraft base na primeira vez.

## 🎮 O que você encontra

- **Quatro mod loaders** — Fabric, Forge, NeoForge e Quilt na mesma instalação
- **Mods, modpacks, resource packs e shaders** direto do **Modrinth** e do **CurseForge**
- **Dependências automáticas** — ao instalar um mod, o launcher baixa junto o que ele precisa
- **Instâncias separadas** — cada versão tem seus próprios saves, mods e configurações
- **Skins com preview 3D** — envie o PNG, gire o modelo e aplique na conta ativa
- **Skins no multiplayer** — publicação de textura e comando `/skin` para servidores com SkinsRestorer
- **Contas offline** — perfis locais com nick e UUID próprios
- **Java automático** — o launcher baixa o Java certo para cada versão
- **Discord Rich Presence** — atividade, instância e tempo de jogo no perfil
- **Console integrado** — logs ao vivo para acompanhar downloads e diagnosticar erros
- **Temas e desempenho** — sete temas de cor e modo de desempenho para PCs modestos
- **Atualização automática** — canais estável e beta

## 📋 Requisitos

- Windows 10 ou 11, 64 bits
- Conexão com a internet (para baixar o jogo e os componentes na primeira vez)
- Espaço em disco suficiente para o launcher, o jogo e os mods que você instalar

## ❓ Perguntas frequentes

<details>
<summary><strong>O download está disponível no site?</strong></summary>
<p>Sim. A versão estável 2.0.0 está disponível na seção Download do site e na página de releases do GitHub, para Windows 10 e 11 de 64 bits.</p>
</details>

<details>
<summary><strong>Vou perder minhas instâncias do SamuLauncher?</strong></summary>
<p>Não. O Zick Launcher reaproveita a pasta <code>%APPDATA%\.samulauncher</code> na primeira abertura. As novas configurações ficam em <code>%APPDATA%\.zicklauncher</code>.</p>
</details>

<details>
<summary><strong>Quais mod loaders são suportados?</strong></summary>
<p>Fabric, Forge, NeoForge e Quilt, escolhidos na criação da instância.</p>
</details>

<details>
<summary><strong>Como funcionam as skins no multiplayer?</strong></summary>
<p>Em servidores offline com o plugin SkinsRestorer, o launcher publica sua textura e gera um comando <code>/skin url</code> pronto para colar no chat.</p>
</details>

<details>
<summary><strong>O Zick Launcher é gratuito?</strong></summary>
<p>Sim. Não há assinatura nem versão paga. O projeto é independente e distribuído sob a licença MIT.</p>
</details>

## 🛠️ Site local

O site é estático (HTML, CSS e JavaScript), sem etapa de build. Para visualizar:

```powershell
python -m http.server 8080
# ou abra index.html diretamente no navegador
```

## ⚠️ Aviso

Zick Launcher é um projeto independente e não é afiliado à Mojang Studios nem à Microsoft. Minecraft é uma marca da Mojang Studios.

## 📄 Licença

Distribuído sob a licença **MIT**. Veja [LICENSE](LICENSE).
