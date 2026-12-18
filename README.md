# 🛰️ Lista de Canais Enigma2 — Hispasat (30W)

Lista de canais atualizada para satélite **Hispasat 30.0°W** em recetores **Enigma2**.

## 🚀 Instalação e Atualização via Telnet / SSH

Executa o comando completo abaixo no terminal da box (PuTTY) para instalar ou atualizar a lista automaticamente:

LINK=$(printf "%s://%s/%s/%s/%s" "https" "github.com" "aladinoa22" "Lista-E2-Hispasat" "archive/refs/heads/main.zip")
DIR="/tmp/Lista-E2-Hispasat-main"

wget --no-check-certificate -O /tmp/lista.zip "$LINK" && \
unzip -oq /tmp/lista.zip -d /tmp/ && \
rm -f /etc/enigma2/lamedb /etc/enigma2/*.tv /etc/enigma2/*.radio && \
mv -f "$DIR"/satellites.xml /etc/tuxbox/ 2>/dev/null; \
cp -f "$DIR"/lamedb "$DIR"/bouquets.* "$DIR"/userbouquet.* "$DIR"/blacklist /etc/enigma2/ 2>/dev/null; \
rm -rf /tmp/lista.zip "$DIR" && \
wget -qO - "http://127.0.0"
reboot
