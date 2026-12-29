# Game Panel iOS Edition (KsuWebUI)

Modulo para **Magisk**, **KernelSU** e **APatch** com interface estilo **iOS (iPhone)**, abertura animada da Pomba Branca, protecao termica **Anti-Travamento**, **Agendador Automatico** de otimizacao e **Mini-Terminal Root**.

## Recursos
- **Interface Estilo iOS Dark:** Telemetria ao vivo (Temperatura, Clock CPU, RAM Livre e ZRAM).
- **Abertura Animada:** Animacao leve em SVG/CSS da Pomba Branca.
- **Modo Jogo (CPU & GPU):** Controle seguro de governadores e clock maximo.
- **Protecao Termica Anti-Travamento:** Reduz o turbo automaticamente ao atingir o limite configurado (38°C a 45°C).
- **Agendador com Hora Marcada:** Limpa RAM/cache, otimiza apps (`bg-dexopt-job`) e organiza armazenamento (`fstrim`) 1x ao dia.
- **Diagnostico & Terminal Root:** Varredura real de bateria, disco, logs fatais e console estilo Termux.
- **Anti-Brick:** Nao modifica particoes do sistema (`/system` ou `/vendor`).

## Como Instalar
1. Baixe o arquivo **`GamePanel-iOS-v8.0.zip`** na aba **Releases**.
2. Abra o **Magisk**, **KernelSU** ou **APatch** > **Modulos** > **Instalar a partir do armazenamento**.
3. Selecione o `.zip` e reinicie o celular.
4. Abra pelo app **KsuWebUI** ou **MMRL**.
