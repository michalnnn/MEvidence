# MEvidence

**Mobilní evidence práce, cest a materiálu pro práci v terénu.**

MEvidence pomáhá vést pracovní záznamy u zákazníků, počítat dopravné a shromažďovat práci i materiál do měsíčních zakázek. Je napsaná ve Flutteru a data ukládá do místní databáze v telefonu.

[Stáhnout poslední APK](https://github.com/michalnnn/MEvidence/releases/latest) · [Všechna vydání](https://github.com/michalnnn/MEvidence/releases)

---

## Obsah

- [Co aplikace umí](#co-aplikace-umí)
- [První použití](#první-použití)
- [Práce se zákazníky](#práce-se-zákazníky)
- [Nová práce a materiál](#nová-práce-a-materiál)
- [Měsíční zakázky](#měsíční-zakázky)
- [Přehled a historie](#přehled-a-historie)
- [Nastavení](#nastavení)
- [Aktualizace](#aktualizace)
- [Data a připojení](#data-a-připojení)
- [Sestavení ze zdrojového kódu](#sestavení-ze-zdrojového-kódu)
- [Řešení potíží](#řešení-potíží)

## Co aplikace umí

- **Měsíční přehled** ukazuje hodiny, kilometry, návštěvy a dopravné bez DPH za aktuální měsíc.
- **Zákazníci** mají název, adresu a IČO. Seznam lze prohledávat. Údaje české firmy lze načíst z ARES.
- **Nová práce** umožňuje vybrat zákazníka a měsíc, zadat čas, popis a kilometry. Cestu lze označit jako cestu tam i zpět.
- **Trasa** se počítá z uložené adresy bydliště na adresu zákazníka pomocí online služeb pro vyhledání adres a silniční trasování.
- **Zboží a materiál** lze přidat v několika položkách s množstvím a cenou za jednotku.
- **Měsíční zakázky** sdružují práci a materiál podle zákazníka a měsíce. Materiál lze přidat také samostatně v detailu zakázky.
- **Historie** nabízí filtr podle zákazníka, rozbalení detailů, zobrazení materiálu u nových pracovních záznamů, obnovení tažením dolů a tlačítkem.
- **Vzhled a jazyk** lze přepnout mezi světlým, tmavým a systémovým režimem a mezi češtinou a angličtinou.
- **Aktualizace** se kontrolují při otevření a návratu do aplikace. Ruční kontrola je dole v Nastavení.

## První použití

1. Nainstaluj APK z [posledního vydání](https://github.com/michalnnn/MEvidence/releases/latest). V části **Assets** vyber soubor s příponou `.apk`.
2. V Nastavení ulož adresu bydliště a sazby za kilometr a hodinu. Podle potřeby zapni DPH a nastav jeho sazbu.
3. V sekci Zákazníci přidej zákazníka ručně nebo zkus načíst údaje podle IČO z ARES.
4. Otevři Novou práci, vyber zákazníka a měsíc. Vyplň čas a případně kilometry a materiál.
5. Ulož záznam. Najdeš ho v Historii a v měsíční zakázce daného zákazníka.

Android může při ruční instalaci APK požádat o povolení instalace z daného zdroje. Před instalací zkontroluj, že soubor pochází z tohoto vydání.

## Práce se zákazníky

V seznamu zákazníků lze hledat podle názvu, adresy nebo IČO. Formulář nového zákazníka umožňuje zadat údaje ručně a použít tlačítko **Načíst z ARES**. Pro dotaz do ARES je potřeba osmimístné IČO a internetové připojení.

Zákazníka s pracovními záznamy aplikace nedovolí smazat. Tím se zachová vazba historie na zákazníka.

## Nová práce a materiál

Formulář obsahuje zákazníka, měsíc, začátek a konec ve formátu `HH:MM`, popis práce a kilometry jedním směrem. Konec musí být po začátku. U cesty tam i zpět se při výpočtu dopravného vzdálenost násobí dvěma.

Tlačítko pro výpočet trasy doplní silniční vzdálenost jedním směrem. Vyžaduje uloženou adresu bydliště, adresu zákazníka a internet. Kilometry lze zadat také ručně.

V části **Zboží / materiál** přidej tlačítkem plus další řádky. Každý řádek má název, množství a cenu za jednotku. Materiál z formuláře se ukládá v kusech a přiřazuje se k pracovnímu záznamu. Prázdné řádky se neukládají.

> Při volbě jiného měsíce formulář používá dnešní den v daném měsíci, případně poslední den kratšího měsíce. Samostatný výběr dne formulář zatím nenabízí.

## Měsíční zakázky

Otevři **Zákazníci → Měsíční zakázky**. Šipkami přepínáš měsíc a tlačítkem založíš zakázku pro zákazníka. Při uložení nové práce se odpovídající zakázka vytvoří automaticky, pokud ještě neexistuje.

Detail zakázky ukazuje součet hodin, kilometrů a ceny materiálu, seznam práce a materiálových položek. Samostatně přidaný materiál může mít vlastní jednotku. Při založení zakázky se k ní mohou připojit starší nepřiřazené pracovní záznamy stejného zákazníka a měsíce.

## Přehled a historie

Přehled shrnuje aktuální měsíc a zobrazuje poslední pracovní záznamy. Historie umožňuje vybrat zákazníka a rozbalit jednotlivý záznam. V detailu jsou čas, dopravné, práce, vypočtený součet a materiál přiřazený k záznamu.

Historii obnovíš tažením dolů nebo tlačítkem obnovit. Před smazáním pracovního záznamu aplikace požádá o potvrzení.

## Nastavení

- **Vzhled** nabízí systémový, světlý a tmavý režim.
- **Jazyk** lze přepnout mezi češtinou a angličtinou.
- **Adresa bydliště** slouží jako výchozí bod výpočtu trasy.
- **Sazby** určují cenu za kilometr a hodinu. DPH lze zapnout a zadat jeho procentní sazbu.
- **Kontrola aktualizací** dole ukazuje aktuální verzi a umožňuje ruční dotaz na GitHub.

Nastavení se ukládá do místní databáze telefonu.

## Aktualizace

Při otevření a návratu do aplikace se kontroluje poslední stabilní vydání v [GitHub Releases](https://github.com/michalnnn/MEvidence/releases). Pokud má vyšší verzi a obsahuje APK, v Přehledu se objeví tlačítko **Aktualizovat aplikaci**. Při nedostupném připojení se automatický banner nezobrazí. Ruční kontrola v Nastavení oznámí chybu.

Tlačítko otevře odkaz na APK v prohlížeči. Po stažení spusť instalaci souboru v telefonu. Instalace přes existující aplikaci vyžaduje stejné ID aplikace a stejný podpisový klíč.

Pro další vydání zvyš verzi v `pubspec.yaml`, například z `1.1.0+2` na `1.2.0+3`. Vytvoř release s tagem `v1.2.0` a přilož jedno univerzální APK. Kontrola porovnává čísla před znakem `+`. První verzi obsahující kontrolu je potřeba nainstalovat ručně.

## Data a připojení

Zákazníci, práce, zakázky, materiál a nastavení jsou uloženy v SQLite v telefonu. Aplikace nemá vlastní cloudovou synchronizaci ani vestavěný export zálohy. Odinstalování nebo vymazání dat aplikace může místní záznamy odstranit.

Internet se používá pro ARES, vyhledání adres přes Nominatim, trasování přes OSRM a kontrolu vydání na GitHubu. Při výpočtu trasy jsou adresy odeslány službě pro jejich vyhledání. Běžné zadávání a prohlížení místních záznamů připojení nepotřebuje.

## Sestavení ze zdrojového kódu

Potřebuješ Flutter s Dart SDK odpovídajícím omezení v `pubspec.yaml`, Android SDK a Javu kompatibilní s Gradlem projektu.

```bash
flutter pub get
flutter build apk --release
```

Výsledné APK najdeš v `build/app/outputs/flutter-apk/app-release.apk`. Pro vývoj na připojeném zařízení lze použít `flutter run`.

Současná konfigurace release sestavení používá vývojový podpisový klíč. Pro dlouhodobé vydávání nastav stálý vlastní klíč a bezpečně jej uchovej. Změna klíče u již nainstalované aplikace zabrání běžné aktualizaci přes původní instalaci. Klíče a hesla neukládej do veřejného repozitáře.

### Přehled souborů

| Umístění | Účel |
| --- | --- |
| `lib/main.dart` | Obrazovky, formuláře a místní databáze |
| `lib/app_updates.dart` | Kontrola vydání na GitHubu |
| `android/app/src/main/` | Android integrace, manifest a ikona |
| `pubspec.yaml` | Verze aplikace a závislosti |

## Řešení potíží

### Trasa se nevypočítá

Zkontroluj internet, uloženou adresu bydliště a adresu zákazníka. Pokud vyhledání adresy nebo trasování selže, můžeš kilometry zadat ručně.

### ARES nic nenajde

Zkontroluj osm číslic IČO a připojení. Název a adresu lze vyplnit ručně.

### Aktualizace se nezobrazuje

Ověř, že má vydání vyšší tag ve formátu `v1.2.0`, je zveřejněné a obsahuje APK v Assets. Ověř také, že nainstalovaná verze už obsahuje funkci kontroly aktualizací. Při chybě připojení použij ruční kontrolu v Nastavení.

### Android odmítne aktualizaci

Zkontroluj, že APK má stejné ID aplikace, vyšší číslo sestavení a stejný podpis jako nainstalovaná verze. Před případnou odinstalací počítej s rizikem ztráty místních dat.

---

**MEvidence** · Flutter · Android · SQLite

