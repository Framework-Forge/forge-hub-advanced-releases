# Forge Hub Advanced

Instale o **Hub Advanced** no PC onde você administra suas cidades. Na VPS ou no computador que hospeda o FiveM, rode o **agente leve**. Um agente pode gerenciar várias bases na mesma máquina.

## Baixar o Hub para Windows x64

[Instalador 1.0.1 (ZIP)](https://github.com/Framework-Forge/forge-hub-advanced-releases/releases/download/advanced-v1.0.1/Forge-Hub-Advanced-1.0.1_x64-setup.zip) · [Versão portátil (ZIP)](https://github.com/Framework-Forge/forge-hub-advanced-releases/releases/download/advanced-v1.0.1/Forge-Hub-Advanced-1.0.1-Portable.zip) · [Histórico de versões](https://github.com/Framework-Forge/forge-hub-advanced-releases/releases)

Extraia o ZIP e execute o programa. Para instalar uma cidade no próprio PC, você também pode usar o [Forge Hub normal](https://github.com/Framework-Forge/forge-hub/releases/latest).

## Baixar o agente para a VPS

| Sistema da VPS | Executável leve | Pacote com guia e inicialização opcional |
| --- | --- | --- |
| Windows x64 | [forge-agent.exe](https://github.com/Framework-Forge/forge-hub-advanced-releases/releases/latest/download/forge-agent.exe) | [ZIP para Windows](https://github.com/Framework-Forge/forge-hub-advanced-releases/releases/latest/download/Forge-Hub-Advanced-Agent-Windows-x64.zip) |
| Linux x64 | [forge-agent](https://github.com/Framework-Forge/forge-hub-advanced-releases/releases/latest/download/forge-agent) | [ZIP para Linux](https://github.com/Framework-Forge/forge-hub-advanced-releases/releases/latest/download/Forge-Hub-Advanced-Agent-Linux-x64.zip) |

## Conectar a cidade

1. No PC, entre no Hub Advanced com o Discord e abra **Central de cidades**. Use **Baixar agente** para escolher o sistema da VPS ou copiar o link direto.
2. Na VPS Windows, abra **forge-agent.exe**. No Linux, rode `chmod +x forge-agent` e depois `./forge-agent` no terminal da pasta do download.
3. Informe no agente o caminho da pasta da base que contém **server.cfg** e **resources**.
4. No PC, clique em **Vincular máquina**. Digite o código no agente em até cinco minutos. Mantenha o agente aberto para o controle remoto.

Para cadastrar outra cidade na mesma máquina, use o comando **add** do agente com a pasta da segunda base e reinicie o agente. Cada cidade precisa de uma porta própria. Consulte o arquivo **LEIA-ME.txt** do pacote para configurar a inicialização do agente.

Use apenas códigos gerados na sua própria conta. Proteja o arquivo de vinculação e não publique logs com dados privados.

[Site da Forge](https://framework-forge.github.io/site/#legacy/install)
