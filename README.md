# R36S com placa GA36-MB

Guia para identificar a variante Allwinner vendida como R36S, fazer backup do cartão original e investigar firmware, controles e USB. Os resultados registrados aqui vieram de uma unidade analisada em 10/12/2026. Outros portáteis com a mesma caixa podem usar placas, chips e telas diferentes.

## Identificação e compatibilidade

| Item | Resultado na unidade analisada |
| --- | --- |
| Sistema do microSD original | EmuELEC 4.7 Nexus, build `4.7-Nexus_devel_20260825153941` |
| Nome exibido no menu START | `ArkOS 2.0 (04242024)(AeUX)`. A versão do sistema vem de `etc/os-release` dentro de `SYSTEM`. |
| Kernel encontrado no cartão | Linux 3.4.39, família sunxi |
| Perfil reconhecido pelo goodluckOS | `GA36-MB A33 Rhododendron`, marcado como suportado no identificador |
| Configuração de tela no cartão | `jd9366_8inch`, 640 × 480, interface DSI com duas lanes |
| Revisão impressa na placa | `GA36-MB V1.2-20260416`, confirmada sob a bateria |
| Inicialização com firmware alternativo | Pendente de teste físico |

O perfil de compatibilidade vem de `script.bin`, a configuração de hardware Allwinner no cartão original. Dois aparelhos com a mesma revisão impressa podem usar componentes diferentes. Para confirmar a revisão física, desligue o portátil e procure a inscrição na placa pela carcaça translúcida ou sob a tampa da bateria, se houver acesso. Se a inscrição estiver escondida pela carcaça, a confirmação exige remover a tampa traseira. Exemplos documentados incluem `GA36-MB V1.0-20250730`, `GA36-MB V1.1-20251025` e `GA36-MB V1.2-20260416`. [Revisões documentadas](https://github.com/Bepok/Debianator#install) · [Exemplo de variantes sob a mesma revisão](https://github.com/CodeZombie/goodluckOS/issues/38)

Para a **GA36-MB V1.2-20260416** desta unidade, o **goodluckOS 0.1.0 para A33** é um candidato a teste. A mesma inscrição aparece em variantes A23, então escolha a imagem a partir do perfil que o identificador reconheceu no cartão original. O projeto oferece dois perfis de tela, e o nome do controlador e a resolução ainda deixam aberta a escolha entre eles. Para um teste físico, use um microSD separado e monte a imagem com os dados de inicialização do cartão original. Imagens de ArkOS para Rockchip atendem a outra família de hardware. [Identificador do goodluckOS](https://codezombie.github.io/goodluckOS/download.html) · [Telas suportadas](https://github.com/CodeZombie/goodluckOS#display-panels) · [Guia de instalação](https://github.com/CodeZombie/goodluckOS/blob/main/USER_GUIDE.md#install-on-a-microsd-card)

### Tutoriais de instalação do ArkOS

EmuELEC e ArkOS são projetos distintos. Nesta unidade, o sistema de fábrica é uma compilação modificada de EmuELEC para Allwinner A33 que exibe a identificação visual do ArkOS. Para escolher firmware, use o chip e o perfil lido do cartão original. [Projeto EmuELEC](https://github.com/EmuELEC/EmuELEC) · [Diferenças de hardware entre as variantes](https://github.com/Bepok/Debianator#install)

O tutorial do canal Smart Tec mostra backup, gravação de uma imagem do ArkOS em outro cartão no Windows e testes de perfis de tela. Ele referencia ArkOS-R3XS e ArkOS-K36, ambos voltados para variantes Rockchip. As imagens do vídeo são incompatíveis com o A33 desta unidade. Trocar arquivos de tela ou imagens de inicialização não altera o processador suportado. [Trecho do tutorial sobre as duas imagens](https://www.youtube.com/watch?v=OfqJmwmubgg&t=270s) · [ArkOS-R3XS](https://github.com/AeolusUX/ArkOS-R3XS) · [ArkOS-K36](https://github.com/AeolusUX/ArkOS-K36/releases)

O instalador do goodluckOS usa os primeiros 128 MiB do cartão de fábrica para identificar a variante e montar a imagem. Para esta unidade, esse trecho foi extraído do backup verificado e guardado localmente em `backup/R36S-TF1-boot-128MiB.img`. Esse arquivo é a entrada do **Firmware Builder**. A imagem que o Builder gerar é a que vai no microSD de teste. No Mac, um gravador de imagem com suporte a arquivos locais, como o Raspberry Pi Imager em **Use custom**, pode gravar essa saída. [Firmware Builder](https://codezombie.github.io/goodluckOS/download.html) · [Raspberry Pi Imager](https://www.raspberrypi.com/documentation/computers/imager.html#write-an-image-file-from-your-computer)

## Backup do cartão original no macOS

1. Desligue o portátil pelo menu e coloque o cartão **TF1-OS** no leitor do Mac.
2. Se aparecer o aviso de disco ilegível, escolha **Ignorar** para manter o cartão conectado. No Utilitário de Disco, escolha **Visualizar → Mostrar Todos os Dispositivos** e identifique o cartão pela capacidade e pelo leitor.
3. Crie uma imagem somente leitura do **dispositivo inteiro**. O backup de disco preserva os setores de inicialização, as partições, os jogos, os saves e as configurações existentes no cartão. [Guia do Utilitário de Disco da Apple](https://support.apple.com/guide/disk-utility/create-a-disk-image-dskutl11888/mac)

Nesta unidade, o leitor Anker detectou o microSD de **15,6 GB** após reencaixe. Foram copiados **30.535.680 setores de 512 bytes**, e o macOS validou o checksum da imagem. A imagem integral e seu SHA‑256 ficam na pasta local `backup/`.

Execute estes comandos na raiz do projeto para conferir os arquivos locais.

```sh
cd backup
hdiutil verify R36S-TF1.dmg
shasum -a 256 -c R36S-TF1.sha256
```

## Leitura da imagem e identificação por hash

O setor inicial tem a assinatura `C3 5A` no lugar esperado para `55 AA`. Isso faz o macOS enxergar o disco físico sem montar suas partições. A análise foi feita em cópias das regiões da imagem, abertas em modo somente leitura. Os setores abaixo correspondem a esta imagem específica. [Análise do formato em outra GA36-MB](https://gist.github.com/CodeZombie/9a89c669faec17c3d11eddb1eede2370)

| Setor inicial | O que foi encontrado |
| ---: | --- |
| 73.728 | FAT16 com logotipo, fontes e imagens da bateria |
| 139.264 | Ambiente de inicialização do U‑Boot |
| 172.032 | Imagem de boot em formato Android, com kernel sunxi |
| 237.568 | FAT16 rotulada `ARKOS`, com o arquivo SquashFS `SYSTEM` |
| 1.286.144 | Partição ext4 de configurações |
| 3.383.336 | FAT32 com diretórios de jogos |

O arquivo `etc/os-release` dentro de `SYSTEM` identifica o EmuELEC. Para reproduzir o hash do `script.bin` desta unidade, leia 39.048 bytes a partir do setor 39.728 da imagem UDRO local. O comprimento foi determinado pelas tabelas internas do arquivo, conforme o identificador público. Use o analisador para determinar o comprimento em outro cartão. [Identificador do goodluckOS](https://codezombie.github.io/goodluckOS/download.html)

```sh
dd if=backup/R36S-TF1.dmg bs=512 skip=39728 count=77 2>/dev/null |
  head -c 39048 |
  shasum -a 256
```

O hash abaixo corresponde ao perfil `GA36-MB A33 Rhododendron`.

```text
4bdfa6b7deacf59d821063accdd5bf7789c70d240dc695fffa3e16f2e83dba6c
```

## Botão FN e RetroArch

No perfil `micro_gamepad` desta instalação, o botão de atalho do RetroArch está mapeado para **SELECT**. O manual da caixa mostra combinações com **FN**. Os atalhos abaixo foram identificados nos arquivos de configuração e ainda aguardam teste em jogo nesta unidade.

| Atalho | Ação configurada |
| --- | --- |
| SELECT + X | Abrir o menu do RetroArch |
| SELECT + START | Sair do jogo |
| L3 + R3 | Abrir o menu pelo atalho global configurado no RetroArch |

Os atalhos aparecem em `etc/retroarch-joypad-autoconfig/micro_gamepad.cfg` no sistema e em `.config/emulationstation/es_input.cfg` e `.config/retroarch/retroarch.cfg` na partição de configurações. Para conferir o mapeamento, teste os atalhos num jogo de Game Boy ou SNES rodando no RetroArch. [Combinações do RetroArch](https://github.com/libretro/RetroArch/blob/master/retroarch.cfg)

### Como testar o FN no menu

Na unidade analisada, o menu **START** do EmulationStation mostra **Emulator Settings** e **Advanced Settings**. A opção **Controller Settings** está ausente da tela principal observada. Faça o teste de captura do botão dentro do RetroArch.

1. Abra um jogo de Game Boy ou SNES. Pressione **SELECT + X** para abrir o **Quick Menu**. O outro atalho encontrado na configuração é **L3 + R3**, apertando os dois analógicos ao mesmo tempo.
2. Volte do **Quick Menu** para o menu principal do RetroArch e abra **Settings → Input → Hotkeys → Hotkey Enable**.
3. Abra a captura do atalho e aperte **FN**. Se aparecer um botão distinto, teste **FN + X**. Se a captura expirar ou mostrar o mesmo botão de **SELECT**, mantenha **SELECT** como atalho.

A reação do botão físico ainda precisa ser observada neste aparelho. O projeto goodluckOS documenta atalhos próprios para o FN. O mod **R36S-GA36-V1.2-MODS-FIX**, baseado no EmuELEC, inclui um serviço específico para o botão. [Atalhos no RetroArch](https://docs.libretro.com/guides/input-and-controls/#hotkeys) · [Atalhos do goodluckOS](https://github.com/CodeZombie/goodluckOS#hotkeys) · [Mod para GA36-MB V1.2](https://github.com/douglaspands/R36S-GA36-V1.2-MODS-FIX#features-and-bug-fixes)

## Jogos, emuladores e personalização

O EmuELEC original monta a partição FAT32 de jogos em `/storage/roms`. No cartão, as pastas abaixo ficam na raiz dessa partição. Copie seus arquivos de jogos ou homebrew para a pasta correspondente em um cartão de testes. Use **Update Gamelists** se estiver disponível, ou reinicie o portátil pelo menu para recarregar a lista. No Mac, a tabela de partições do cartão de fábrica exige acesso por offset ou uma cópia de trabalho preparada para o Finder. O backup integral serve como referência para preservar o layout de inicialização.

| Sistema | Pasta | Exemplo de formato aceito | Emulador ou core disponível |
| --- | --- | --- | --- |
| NES | `nes/` | `.nes` | Nestopia, FCEUmm |
| Game Boy e Game Boy Color | `gb/`, `gbc/` | `.gb`, `.gbc` | Gambatte, SameBoy, mGBA |
| Game Boy Advance | `gba/` | `.gba` | mGBA, gpSP |
| Super Nintendo | `snes/` | `.sfc`, `.smc` | Snes9x e variantes |
| Mega Drive | `megadrive/` | `.md`, `.gen` | Genesis Plus GX, PicoDrive |
| PlayStation | `psx/` | `.chd`, `.cue` com seu `.bin` | PCSX ReARMed |
| PSP | `psp/` | `.iso`, `.cso` | PPSSPP |

O `es_systems.cfg` da partição de configurações define pastas, extensões e opções de emulação. Para trocar entre cores já instalados, procure a opção por sistema em **Emulator Settings** ou nas opções avançadas do jogo, quando disponíveis. Para acrescentar um core, o arquivo precisa ser uma biblioteca Linux ARM de 32 bits compatível com o RetroArch desta compilação. O diretório configurado é `/storage/cores`. Para aparecer como opção no EmulationStation, o core também precisa estar cadastrado no sistema correspondente. A pasta de BIOS configurada é `/storage/roms/bios`. [Configuração de sistemas do EmulationStation](https://github.com/EmuELEC/emuelec-emulationstation/blob/EmuELEC/SYSTEMS.md) · [Diretórios do RetroArch](https://docs.libretro.com/guides/change-directories/)

O menu **UI Settings** permite escolher temas já instalados. O cartão analisado veio com o tema `theme-EPIC-CODY`. O EmulationStation também oferece coleções de jogos e configurações de scraper. No RetroArch, use o **Quick Menu** para testar filtros e remapeamento por jogo ou por core. Capas, listas de jogos, saves e configurações podem ser copiados pelo cartão. Logotipo de inicialização e arquivos do sistema também ficam na imagem, mas mudanças nesses arquivos devem ser testadas em uma cópia do cartão. [Remapeamentos por jogo e por core](https://docs.libretro.com/guides/overrides/#input-remaps) · [Filtros do RetroArch](https://docs.libretro.com/guides/shaders/)

O **goodluckOS** é outra opção para a placa Allwinner A33. O projeto oferece acesso a `HOME` para jogos, saves, cores e ports, além de suporte a TF2 nas variantes compatíveis. O funcionamento de TF2, OTG e do perfil de tela com esse firmware ainda precisa ser testado nesta unidade. [Jogos e TF2 no goodluckOS](https://github.com/CodeZombie/goodluckOS#how-do-i-add-games) · [Guia de cores e saves](https://github.com/CodeZombie/goodluckOS/blob/main/USER_GUIDE.md)

## Registro de testes

| Data | Teste | Resultado |
| --- | --- | --- |
| 10/12/2026 | Cabo OTG direto ao Mac com o sistema original | O portátil não apareceu na lista USB nem como disco. |
| 10/12/2026 | Leitor Anker com TF1-OS | O microSD apareceu como disco externo de 15,6 GB. O macOS exibiu o aviso de disco ilegível. |
| 10/12/2026 | Cópia integral e verificação | Todos os setores físicos copiados. Checksum interno validado e SHA‑256 salvo localmente. |
| 10/12/2026 | Inspeção das regiões de boot, sistema e jogos | Configurações e diretórios acessíveis pela imagem do cartão. |
| 10/12/2026 | Comparação do `script.bin` | Perfil `GA36-MB A33 Rhododendron` reconhecido pelo goodluckOS. |
| 10/12/2026 | Conferência visual sob a bateria | Inscrição `GA36-MB V1.2-20260416` confirmada na placa. |
| 10/12/2026 | Inspeção dos menus, controle e emuladores | Mapeamento de controle, catálogos de sistemas, cores ARM de 32 bits e pastas de jogos confirmados nos arquivos do cartão. |
| 10/12/2026 | Conferência da tela real do menu START | O menu principal mostra **Emulator Settings** e **Advanced Settings**. O teste do FN passa pelo RetroArch dentro do jogo. |
| 10/12/2026 | Conferência do tutorial de ArkOS e recorte do backup | Os links do vídeo apontam para variantes Rockchip. Os 128 MiB extraídos para o goodluckOS são idênticos ao início da imagem de backup e têm o mesmo perfil A33. |

Ao registrar um novo teste, anote a revisão da placa quando conhecida, a versão do firmware, o cartão usado e o resultado observado.
