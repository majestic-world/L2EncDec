<p align="center">
  <img src="./assets/icon.ico" width="96" height="96" alt="">
</p>

<h1 align="center">L2Enc</h1>

<p align="center">
  <strong>Cifra e decifra arquivos do cliente de Lineage II.</strong><br>
  Arraste um ou mais arquivos sobre o executável para convertê-los.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Plataforma-Windows-356FA3" alt="Plataforma: Windows">
  <img src="https://img.shields.io/badge/Linguagem-Rust-555555" alt="Linguagem: Rust">
</p>

<p align="center">
  <a href="#como-usar"><strong>Como usar</strong></a> ·
  <a href="#formatos">Formatos</a> ·
  <a href="#compilação">Compilação</a> ·
  <a href="./LICENSE">Licença</a>
</p>

## Como usar

**Faça uma cópia antes de converter.** O L2Enc substitui cada arquivo processado pelo resultado.

**No Explorador de Arquivos:** arraste os arquivos sobre o L2Enc.exe. A janela exibe o progresso, mostra o resultado e espera que você pressione Enter para fechar.

**No PowerShell:** na pasta do executável, passe os caminhos dos arquivos como argumentos:

```powershell
.\L2Enc.exe ".\arquivo.dat" ".\audio.ogg"
```

O programa informa o resultado de cada arquivo e retorna **0** se todos forem processados com sucesso ou **1** se algum falhar.

### Formatos

O L2Enc identifica a operação pelo conteúdo do arquivo e, quando necessário, usa o nome para escolher o formato de saída.

| Formato | Decifra | Arquivos que pode cifrar nesse formato |
|---|---|---|
| Lineage2Ver111 | Sim | Pacotes .u, .uax, .unr, .uix, .ukx, .usx, .usk; textos .htm e .int; interface.xdat, ttfontinfo.ini e localization.ini |
| Lineage2Ver120, Lineage2Ver211 e Lineage2Ver212 | Sim | Apenas decifra |
| Lineage2Ver121 | Sim | Texturas .utx, .ugx e imagens .bmp |
| Lineage2Ver413 | Sim | Tabelas .dat, l2.ini e user.ini |
| OGG | Sim | Áudio .ogg |

## Compilação

Requisitos no Windows: Rust com suporte à edição 2024, Make e Windows SDK (para incorporar o ícone e os dados de versão).

```sh
make build
```

O executável é gerado em **target/release/L2Enc.exe**. Para rodar os testes:

```sh
cargo test
```

## Licença

[MIT](./LICENSE) © 2026 Mk (Majestic World Studio)
