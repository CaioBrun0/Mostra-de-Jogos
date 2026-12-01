[readme_md.md](https://github.com/user-attachments/files/35653463/readme_md.md)
# 🎮 DE1-SoC | Mostra de Jogos & Coprocessadores Gráficos

Este repositório contém o código-fonte da *Landing Page* unificada da turma de **Laboratório de Sistemas Digitais (UEFS)**. O objetivo deste site é exibir os 4 projetos finais de hardware e software desenvolvidos na placa FPGA DE1-SoC.

A página já está online e configurada com *Deploy* Contínuo (CI/CD) via Vercel. Qualquer alteração aprovada na branch `main` será refletida no site automaticamente.

## 🎯 Objetivo do Repositório

Reunir em um único portfólio os jogos desenvolvidos pelas equipes da disciplina, documentando as regras de cada jogo, a arquitetura de hardware (Verilog) e o desenvolvimento do motor gráfico/lógica em C (HPS).

🌐 **Acesse o site ao vivo: https://mostra-de-jogos.vercel.app/

## 🛠️ Passo a Passo: Como adicionar o projeto da sua equipe

Para garantir que o layout *cyberpunk/arcade* do site não quebre, sigam o fluxo de **Pull Request** abaixo para adicionar as informações do grupo de vocês:

### 1. Faça o Fork e o Clone

1. Clique no botão **Fork** no canto superior direito deste repositório para copiá-lo para a sua conta do GitHub.
2. Clone o repositório para o seu computador local:
   ```bash
   git clone https://github.com/CaioBrun0/Mostra-de-Jogos.git
   ```

### 2. Adicione as Imagens/Vídeos

1. Coloque a imagem de captura de tela (ex: `gameplay_equipe2.png`) ou um vídeo curto (`.mp4`) do jogo da sua equipe dentro da pasta `docs/evidencias/`.
2. Certifique-se de que a imagem ou vídeo tenha uma boa resolução e esteja recortada corretamente (recomendado proporção 4:3 ou 16:9).

### 3. Edite o arquivo `index.html`

1. Abra o arquivo `index.html` no seu editor de código favorito (recomendamos o VS Code).
2. Role o código até encontrar o comentário indicando a seção reservada para a sua equipe (ex: `<!-- PROJETO 2: [COLEGAS] -->`).
3. Substitua as tags e textos marcados com `[ ]` pelas informações exatas do seu jogo:
   * **Título do Jogo:** Edite o texto dentro de `<h2 class="game-title">`.
   * **Caminho da Mídia:** Altere o `src` da tag `<img src="docs/evidencias/sua_imagem.png">`. (Se for usar vídeo, veja o exemplo da Equipe 1 no código).
   * **Link do Repositório da Equipe:** Insira o link do GitHub de vocês no `href` da tag `<a href="LINK_AQUI">`.
   * **Regras e Implementação:** Preencha os parágrafos descrevendo os detalhes de hardware (Verilog/FPGA) e software (C/ARM).

### 4. Commit e Pull Request

1. Salve o arquivo e faça o commit das suas alterações no terminal:
   ```bash
   git add .
   git commit -m "feat: Adiciona o projeto da Equipe X"
   git push origin main
   ```
2. Volte à página do seu repositório *forkado* no GitHub e abra um **Pull Request (PR)** apontando para este repositório principal.
3. Aguarde a nossa revisão. Assim que o PR for aceito (*Merged*), o Vercel atualizará o site ao vivo em poucos segundos! ⚡

## 💻 Rodando o site localmente (Para testes)

Se quiser visualizar como o site ficou na sua máquina antes de abrir o PR, você não precisa instalar ferramentas complexas. Use um servidor local simples:

**Opção 1: Via Python (Terminal)**
1. Abra o terminal na pasta do projeto.
2. Rode o comando:
   ```bash
   python3 -m http.server 8000
   ```
3. Acesse `http://localhost:8000` no seu navegador.

**Opção 2: Via VS Code (Live Server)**
1. Instale a extensão **Live Server** de Ritwick Dey.
2. Abra o arquivo `index.html`.
3. Clique em **"Go Live"** no canto inferior direito do editor (na barra azul). O navegador abrirá a página automaticamente.

---
*Desenvolvido em Feira de Santana - BA | Operação DE1-SoC © 2026*
