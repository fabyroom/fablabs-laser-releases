# FabLabs Laser

Programma di controllo per incisori laser GRBL (Sculpfun S9): disegni SVG, foto, testo,
test dei materiali e invio dei lavori al laser via USB.

**Versione 0.8.0**

| Sistema | Scarica | Note |
|---|---|---|
| Windows 10/11 | [FabLabsLaser-Setup.exe](https://github.com/fabyroom/fablabs-laser-releases/raw/main/FabLabsLaser-Setup.exe) | Installatore consigliato. Se Windows avvisa: *Ulteriori informazioni → Esegui comunque* |
| Windows (senza installare) | [FabLabsLaser.exe](https://github.com/fabyroom/fablabs-laser-releases/raw/main/FabLabsLaser.exe) | Un solo file, da mettere in una cartella tua |
| Mac Apple Silicon (M1–M4) | [FabLabsLaser-mac-arm64.dmg](https://github.com/fabyroom/fablabs-laser-releases/raw/main/FabLabsLaser-mac-arm64.dmg) | Al primo avvio: *Impostazioni di Sistema → Privacy e sicurezza → Apri comunque* |
| Mac Intel | [FabLabsLaser-mac-x64.dmg](https://github.com/fabyroom/fablabs-laser-releases/raw/main/FabLabsLaser-mac-x64.dmg) | Come sopra |
| Linux (Ubuntu, Debian, Mint) | [fablabs-laser_0.8.0_amd64.deb](https://github.com/fabyroom/fablabs-laser-releases/raw/main/fablabs-laser_0.8.0_amd64.deb) | Poi: `sudo usermod -aG dialout $USER` e rientra nella sessione |
| Android 7+ | [FabLabsLaser.apk](https://github.com/fabyroom/fablabs-laser-releases/raw/main/FabLabsLaser.apk) | Consenti «Installa app sconosciute» al browser. Serve un cavo USB-OTG tra telefono e laser |
| Linux (qualsiasi) | [FabLabsLaser-x86_64.AppImage](https://github.com/fabyroom/fablabs-laser-releases/raw/main/FabLabsLaser-x86_64.AppImage) | Rendilo eseguibile e avvialo; vale la stessa nota sul gruppo dialout |

Su Windows il programma si aggiorna da solo: quando esce una nuova versione ti avvisa all'avvio.
Su Mac e Linux ti avvisa e apre questa pagina.

## Novità

- Compatibile con altri laser GRBL: Sculpfun S9/S10/S30, Atomstack, Ortur Laser Master 3, Creality Falcon, xTool D1 Pro, Two Trees TTS-55 e «Altro laser GRBL»
- Riconosce il modello quando il laser lo comunica, altrimenti lo scegli tu in Impostazioni macchina
- Collegamento in Wi-Fi/rete per i laser che lo supportano (grblHAL, FluidNC, Ortur LM3…)
- Homing per i laser con finecorsa: la testa va nell'angolo di riferimento e il piano viene calcolato da lì
- Materiali adattati alla potenza del tuo laser come punto di partenza
- Android: supporto anche per i chip USB CP2102 e FTDI
- Velocità della porta USB selezionabile

## Controllo dei file (SHA256)

```
a66780da23103beaf12432b418508966b31a2a3a787f9468a5b6cdaa8667c1ef  ANDROID_VERSION
40ae894c71876553f94192cef874794a9de3aff2c4dc0bc112556bf7a83c46b7  FabLabsLaser-Setup.exe
6d5a37cc8defa31f7c84f84a8bbb0f911f61ba37e1e32467947a7d8c2bb2e885  FabLabsLaser-mac-arm64.dmg
6f5d10a9731fd865d4a193bdb9e7451f2714dfd62b25fbe1a2b0c3176d2bd244  FabLabsLaser-mac-x64.dmg
b8fed72816ec5fd62aa50a4ab65885d3eb7343ae972a144fe8ae332e0c70e0b9  FabLabsLaser-x86_64.AppImage
ebd083d0c73310b284a81c59334e33b846aba7888a5a517b33ca664bdf9de4b4  FabLabsLaser.apk
4ac93160bd1116b0398aa4be937de009f7be9e996fc70fe4becb34c3f2bb89ec  FabLabsLaser.exe
a66780da23103beaf12432b418508966b31a2a3a787f9468a5b6cdaa8667c1ef  VERSION
7cd0c5e1ed2cbe1c4267c96750755546ca121458dbf88ee1fe52fd6aaa06d639  fablabs-laser_0.8.0_amd64.deb
```
