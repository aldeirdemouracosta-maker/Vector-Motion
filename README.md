# Vector Motion

Estúdio de stop motion para criar comédias quadro a quadro. A edição Live reúne o editor, roteiros por tema e as vozes brasileiras Cadu e Faber em um ambiente Debian 13 para computadores x86-64.

## Versão de teste 1.1.1

[Consultar versões e downloads](https://github.com/aldeirdemouracosta-maker/Vector-Motion/releases)

A imagem de teste estará disponível quando aparecer **Vector-Motion-Live-Integrada.iso** nos anexos da versão. Os arquivos automáticos “Source code” contêm apenas o conteúdo deste repositório.

| Arquivo | Uso |
| --- | --- |
| Vector-Motion-Live-Integrada.iso | Mídia de partida de 775.110.656 bytes |
| VMSTUDIO.img | Disco de dados opcional de 512 MiB |
| SHA256.txt | Verificação dos arquivos antes do primeiro uso |

### Primeiro teste

1. Confira o SHA-256 da ISO. No PowerShell, execute `Get-FileHash .\Vector-Motion-Live-Integrada.iso -Algorithm SHA256`.
2. Configure uma máquina virtual x86-64 com 3 núcleos, 8 GB de RAM, vídeo VGA e BIOS ou UEFI sem Secure Boot. Conecte a ISO como DVD de partida.
3. Para manter os projetos, conecte antes de iniciar uma cópia gravável de `VMSTUDIO.img` como segundo disco RAW VirtIO. Preserve o original vazio.
4. Abra **Roteiros · Vozes · Projetos**. Em **Projetos**, confira o espaço disponível. Em **Roteiros**, escolha um tema, edite as falas e monte a cena. Salve o projeto antes de substituir uma cena.
5. Exporte um MP4 em 720p e use **Salvar no VMSTUDIO**. Encerre com Ctrl+Q e aguarde o desligamento.

**Sem o disco preparado, os arquivos da sessão Live são temporários.** O salvamento direto aceita até 128 MiB por arquivo. O disco de projetos contém o marcador VECTOR.OK e não deve ser usado como mídia de partida.

### Escopo do teste

A edição Live funciona sem login ou internet. MiniLM seleciona comédias preparadas por afinidade com o tema. A montagem automática produz quadros de 768 × 432 a 8 fps, com até 60 segundos por montagem. O editor também permite trabalhar com imagens próprias, editar áudio e exportar MP4, GIF e sequência PNG.

A imagem não inclui instalador. A validação em computadores físicos, incluindo câmera, microfone e aceleração de vídeo, continua pendente. Ao relatar um erro, indique o modo de partida, o hardware e os passos para reproduzi-lo.

SHA-256 da ISO 1.1.1

```text
789275bf39f2625e57ad8603f6e3b00257b61cef3e540144e850cbacb5c71c83
```

