# ARHIVE.md

**Status:** arhivirano, kod na grani `master` (default).
**Nastalo:** 2020., kao Windows klon `touch` alata s integracijom u shell.
**Problem koji je rješavao:** mijenjanje vremena datoteke iz kontekstnog izbornika i iz komandne linije, što Windows nativno ne nudi.

## Što je
`touch.cpp` (~120 linija) na `CreateFile` i `SetFileTime`, uz `BArgParser` iz istoimenog repoa, plus Inno Setup skripta koja dodaje `*\shell\Touch` u registry i putanju u `HKCU\Environment\PATH`.

## U kojem je stanju stalo
Radi na Windowsu gdje je buildan, za pojedinačnu datoteku.

## Što ne radi danas
- repo nije samostalan: nema `.sln`, nema `BArgParser`, `BArgItem` ni `BUtils.h`, a include i lib putanje su hardkodirane na `C:\Users\Boris\Documents\Visual Studio 2010\Projects\Win32\...`
- `CreateFile` se provjerava s `hFile != 0` i `GetLastError()`, a `GetLastError` je definiran samo nakon neuspjeha, pa se uspjeh može prijaviti kao greška; pravi test `INVALID_HANDLE_VALUE` ne postoji
- `if(lastError)` pretvara neuspjeh u uspjeh kad je kod 0, a na grešci `SetFileTime` ne zove `CloseHandle`, pa handle curi
- `Int32x32To64(tt, 10000000)` truncira `time_t` na 32 bita, pa sve od 2038-01-19 i sve prije 1970 dobije pogrešan timestamp
- `-c` mijenja i access i write vrijeme (`|| arg2.found()`), pa zastavica ne znači što piše u helpu
- `dwShareMode = 0` znači da ne može touchati datoteku otvorenu u drugom procesu
- nema `FILE_FLAG_BACKUP_SEMANTICS`, pa se direktoriji ne mogu touchati
- "Missing file name(s)" završi s exit kodom 0
- `-t` ovisi o `makeFrom(time_t&)` bugu iz ArgParser-a: `touch -t smece file` upiše neinicijalizirani timestamp
- installer: uninstall može razarati PATH upisom ekspandiranog `REG_EXPAND_SZ` natrag, `Icon` indeks je `-1`, a `Source` putanja gleda dvije razine iznad repoa

## Za oživljavanje
Dan popravaka (provjere handleova, 64-bitni FILETIME, share mode, exit kodovi, semantika `-c`) plus ArgParser i BUtils kao submodule ili vendored kopija, inače nema builda. Instalacijski skript koji PATH ne dira ili ga dira tako da čuva originalni string.

Danas bi za isti problem Rust s `windows-rs` i `filetime` crateom, oko 80 linija.

---
Recenzija: 2026-12-15 (Alan)
