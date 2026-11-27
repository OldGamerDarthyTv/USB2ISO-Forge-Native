# USB2ISO Forge – note per IA / AI notes
Progetto di Luigi Sestili Spurio (OldGamerDarthy) – **#OGD Productions** (mai "#OGD & Company").
Collocazione di queste note: `A:\Lavori Programmazione 2025-2026\IA NOTES 4.0.8` (MAI nella cartella dell'app).

## Cos'è
App Windows "opposta a Rufus": clona una chiavetta avviabile (Windows, Linux o altro) in un file ISO.
L'ISO contiene solo i file (non lo spazio vuoto della chiavetta).

## Due edizioni (stessa UI WPF .NET 10, scelta finale dopo i test dell'utente)
- **Classic** (`src/USB2ISOForge.Classic`, define `EDITION_CLASSIC`): genera ed esegue `oscdimg.exe` (Windows ADK).
  Per Windows deve produrre ESATTAMENTE:
  `oscdimg -m -o -u2 -udfver102 -k -bootdata:2#p0,e,b<M:\boot\etfsboot.com>#pEF,e,b<M:\efi\microsoft\boot\efisys.bin> -l"<LABEL>" M:\ "<out.iso>"`
  (verificato dal test `tests/Shared.Check`). Per Linux usa `-j1`; oscdimg NON scrive la boot info table → BIOS ISOLINUX/GRUB non garantito (l'app avvisa).
- **Native** (`src/USB2ISOForge.Native`, define `EDITION_NATIVE`): nessun oscdimg/PowerShell/cmd. Usa `src/OGD.IsoEngine`.

## Motore OGD.IsoEngine (net10.0, nessuna dipendenza Windows → testabile su Linux)
- `IsoBuilder`: UDF 1.02 (PVD/IUVD/PD/LVD/USD/TD a 32 e 48, LVID 64, AVDP 256 + ultimo settore, partizione da 257)
  + ISO 9660 livello 2 + Joliet (UCS-2, max 103 caratteri) che puntano agli STESSI extent dei file; multi-extent ISO per file > 4 GB.
  VD: 16 PVD, 17 Boot Record, 18 Joliet SVD, 19 Terminator, poi BEA01/NSR02/TEA01 contigui.
- El Torito: validation entry + default (BIOS) + section header 0x91/0xEF (UEFI). Load size: etfsboot = dimensione/512 (8), altri = 4.
- Boot info table (offset 8, 56 byte) per isolinux/GRUB eltorito.img: automatica se il file non è etfsboot.com; file escluso dalla deduplica.
- `EfiImageBuilder`: genera FAT16 (8.3 + LFN) dalla cartella `EFI` (o solo `EFI\BOOT` se > 64 MB) per chiavette Linux fatte con Rufus.
- `BootDetector`: rileva Windows / LinuxGrub / LinuxIsolinux / Generic e i candidati BIOS/UEFI (ricerca case-insensitive).
- Esclusi sempre: `System Volume Information`, `$RECYCLE.BIN`; reparse point saltati.
- Etichetta: copiata così com'è (ASCII stampabile) in PVD/Joliet/UDF – importante per Fedora/Arch che bootano per label.

## Verifiche già fatte (Linux, 2026-11-27)
7-Zip / udfinfo / isoinfo / xorriso: tutti i file identici (UDF e Joliet), nomi Unicode, file 1,2 GB multi-extent;
El Torito BIOS+UEFI / solo UEFI / solo BIOS / nessun boot; boot info table = formato xorriso; FAT EFI ok con fsck.fat;
QEMU BIOS con veri file Microsoft (da I:\ dell'utente): etfsboot → bootmgr legge l'ISO (errore 0xc000000f atteso perché boot.wim non incluso).
QEMU UEFI: "No mapping" anche con ISO di riferimento xorriso → problema dell'ambiente VM, non del motore. L'utente testerà da sé (niente VM).
Il codice WPF NON è stato compilato nell'ambiente di sviluppo (manca il targeting pack WindowsDesktop): primo build da fare su Windows con `build.bat`.

## Convenzioni dell'utente da rispettare
- Prima di fixare: elencare SEMPRE prima i problemi, poi correggere.
- A ogni modifica sostanziale aumentare la versione (unico punto: `src/Shared/Shared.props`; build.ps1 la legge per i setup).
- Linguaggi/strumenti all'ultima versione stabile (.NET 10, Inno Setup 6.x).
- Istanza unica; il setup chiude l'app, chiede se disinstallare la versione esistente, una sola voce nel Pannello di controllo (AppId fissi diversi per Classic/Native).
- UI: tema scuro minimale (#0F1117, accenti ciano #22D3EE → viola #8B5CF6 → rosa #EC4899), IT/EN (`Loc.cs`, chiavi identiche nelle due lingue).
- Crediti: #OGD Productions + Microsoft (oscdimg) + community + open source + Claude.

