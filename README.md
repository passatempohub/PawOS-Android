# PawOS Android 🐾

ROM personalizada com Android 10 para o tablet **M7S Plus (ML-JI08)**, criada usando como base o Android **Caos**.

> ⚠️ **Versão ainda não testada no tablet.** Os passos abaixo são o procedimento comum do TWRP e não foram confirmados neste aparelho.

## ⚠️ Antes de instalar

- Use **somente** no M7S Plus modelo **ML-JI08**. Confira o modelo na etiqueta ou na caixa. Em outro aparelho, o tablet pode parar de ligar.
- Faça backup dos seus arquivos. A instalação apaga os dados do tablet.
- No TWRP, faça um backup das partições Boot, System, Vendor e Data e copie para fora do tablet.
- Você vai precisar de um **cartão SD** ou de um **pendrive com cabo OTG** para colocar o `system.img` e os GApps e para guardar o backup fora do tablet.
- Deixe a bateria com pelo menos 60%.
- **NUNCA apague a partição Vendor no TWRP.**
- Instale por sua conta e risco.

## 📥 Download

Baixe o `PawOS-system-img.zip` na [página da versão 1.0](https://github.com/passatempohub/PawOS-Android/releases/tag/pawos-v1.0).

## 🔧 Instalação pelo TWRP

É preciso já ter o TWRP instalado no tablet.

1. Extraia o zip para obter o arquivo `system.img` e copie-o para um cartão SD.
2. Reinicie o tablet no TWRP e faça o backup (Boot, System, Vendor e Data), copiando-o para fora do tablet.
3. Toque em **Wipe → Advanced Wipe** e marque **Dalvik/ART Cache**, **Cache**, **System** e **Data**. **Não marque Vendor — nunca apague a partição Vendor.** Deslize para confirmar. **Isso apaga seus dados.**
4. Toque em **Install → Install Image**, escolha o `system.img`, selecione **System Image** e deslize para confirmar.
5. Toque em **Reboot → System** e teste o PawOS **sem GApps** primeiro. A primeira inicialização pode demorar.
6. Se funcionar, volte ao TWRP e instale o pacote **GApps core** (Install → escolha o zip dos GApps), **sem apagar a partição Data** desta vez.
7. Toque em **Reboot → System**.

## 🛠️ Se algo der errado

Se o tablet não iniciar, volte ao TWRP e use **Restore** para recuperar o backup.

## 🙏 Créditos

- PawOS: Passatempo Hub
- Base: Android Caos
