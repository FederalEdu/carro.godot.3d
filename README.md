# Carro Godot 3D - Atualizacoes

Repo publico so com os arquivos de atualizacao do jogo (sem
codigo-fonte). O jogo consulta `version.json` ao abrir e, se
houver versao nova, baixa o APK (celular) ou o zip do Windows (PC)
da release correspondente.

## Publicar uma versao nova
1. Criar release com tag `vX.Y.Z` anexando `carro-godot-3d.apk` e
   `carro-godot-3d-windows.zip`.
2. Atualizar `version.json` com a versao e as URLs da release.
