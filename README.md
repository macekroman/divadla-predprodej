# Divadla – sály a volná místa

Neoficiální rozcestník: seznam představení Městského divadla Brno, Národního divadla Brno,
Slováckého divadla Uherské Hradiště, Jihočeského divadla, Hudebního divadla Karlín, Divadla J. K. Tyla Plzeň,
Národního divadla moravskoslezského, Divadla Hybernia, Moravského divadla Olomouc, Slezského divadla Opava,
Divadla Lucie Bílé, Divadla Kalich, Národního divadla Praha, Východočeského divadla Pardubice, Divadla F. X. Šaldy Liberec
a Horáckého divadla Jihlava s počtem volných míst, cenami a tlačítkem, které otevře mapu sálu v prodejním systému Colosseum –
i u představení, jejichž předprodej ještě nezačal (kromě DJKT). Divadlo Bolka Polívky, Divadlo Husa na provázku
a HaDivadlo prodávají přes GoOut, tlačítko tam otevře jeho prodejní formulář.
U Divadla Broadway (Ticketportal) jsou jen termíny a odkaz, bez volných míst a cen. Nákup probíhá výhradně
na webech divadel, GoOut a Ticketportalu.

## Jak to funguje

- MDB: seznam představení se bere z API webu `https://www.mdb.cz/api/event/events`. Volná místa se počítají
  z mapy sálu, která se načítá při každém běhu – `availableCapacity` z API se s mapou rozchází (i o desítky míst).
- NdB: program se čte z HTML stránek `https://www.ndbrno.cz/program/?month=M&years=R`;
  z formuláře „Vstupenky“ se bere `eventid` (prodejní systém `online.colosseum.eu`, `mrsid=83`).
- Slovácké divadlo: celý program je na stránce `https://www.slovackedivadlo.cz/program` (rok z nadpisů
  měsíců, počet volných míst z popisku „Zbývá N vstupenek z M“); prodejní systém
  `evstupenky.slovackedivadlo.cz` (`mrsid=1`, cesta `/divadlo/standard/Hall/...`).
- Jihočeské divadlo: celý program je v kalendáři na hlavní stránce `https://www.jihoceskedivadlo.cz`
  (datum bez roku, tlačítko Hlídací pes znamená vyprodáno); prodejní systém `vstupenky.cbsystem.cz`
  (`mrsid=411`, dřív 4; cesta `/jihoceske-divadlo/standard/Hall/...`).
- Hudební divadlo Karlín: program z API webu `https://www.hdk.cz/api/performance-schedule` (bez hlavičky
  `Referer` odpoví 403); `prdid` je `eventid` v Colosseu, `available` počet volných míst, jak ho ukazuje web
  (mapa sálu se proto načítá jen při jeho změně). Prodejní systém `vstupenky.hdk.cz` (`mrsid=256`, cesta
  `/hudebnidivadlokarlin/standard/Hall/...`).
- Divadlo J. K. Tyla Plzeň: celý program je na stránce `https://www.djkt.eu/program` (měsíce `id="month-RRRR-MM"`,
  soubor ze třídy `ensemble-…`, „Posledních N vstupenek“ jako počet volných míst). Prodává přes novější verzi
  Colossea (Plzeňská vstupenka, `rezervace.plzenskavstupenka.cz`, `mrsid=6`): představení má stálou adresu
  `/Hall/Event?eventId=…&mrsid=6`, na kterou vede tlačítko přímo, a mapu sálu vrací `/Hall/GetHall?eventId=…`
  (s hlavičkou `X-Requested-With`, ve stejné session). Cenu nese jen volné místo, kategorie bez volných míst
  proto v rozpadu cen chybí. Velké sály mohou být rozdělené na sektory (načítají se po jednom), foyer bývá
  bez místenek (jen ceny). Představení před začátkem předprodeje nemají na webu ID akce, takže u nich odkaz chybí.
- Národní divadlo moravskoslezské: celá zveřejněná část sezóny je na stránce
  `https://www.ndm.cz/cz/program/aktualni-mesic/` (program je v ní dvakrát, bere se podle `eventid`). Každé
  představení má dva formuláře – `mrsid=114` jsou vstupenky, `mrsid=168` abonentní systém (Moje ABO). Vyprodaná
  představení `eventid` nemají. Prodejní systém `prodej.ndm.cz` (cesta `/ndm/standard/Hall/...`).
- Divadlo Hybernia: celý program včetně proběhlého je na stránce `https://www.hybernia.eu/program/` (dny
  `id="perf-day-RRRR-M-D"`, žánr ze štítků); hostující představení s prodejem jinde mají jen „Více informací“
  a vynechávají se. Prodejní systém `booking.hybernia.eu` (`mrsid=294`, cesta `/hybernia/standard/Hall/...`).
- Moravské divadlo Olomouc: program se načítá po stránkách z `https://moravskedivadlo.cz/cs/_ajax/filtered/N/list`
  (JSON s HTML v `content`, `remainder` je počet zbývajících; datum bez roku). Prodává přes Webticket, který je
  vložený do stránky představení `…/vstupenky/<id>` – tam vede tlačítko a odtud se bere ID akce Webticketu
  (`wt3Akce({id : …})`). Místa jsou v `https://www.webticket.cz/api/1.t/data/akce.jsonp?idAkce=…` v `akced`
  (`st` 0 volné, 2 rezervované, -1 mimo prodej, `ce` cena); prodaná místa v datech chybí, takže u MDO jsou jen
  volná místa po cenách, bez počtu míst celkem.
- Slezské divadlo Opava: program na stránce `https://www.slezskedivadlo.cz/program` (zhruba dva měsíce dopředu,
  „Prodej od …“ je začátek předprodeje); od prosince 2026 novější verze Colossea jako u DJKT
  (`divadlo-opava.colosseum.eu/Hall/Event?eventId=…&mrsid=1`). Scény SDO nemá.
- Divadlo Lucie Bílé: celý program na stránce `https://www.divadloluciebile.cz/program/` (rok z nadpisů měsíců,
  štítek `transferred` = vyprodáno nebo přeloženo); prodejní systém `online.colosseum.eu` (`mrsid=243`, cesta
  `/dlb/standard/Hall/...`).
- Divadlo Kalich a Komorní Kalich: celý program je na hlavní stránce `https://www.divadlokalich.cz` (scéna
  v `data-scene`; Prima Hvězdné léto a Divadlo Palace se vynechávají). Prodej přes Webticket na stránce
  `…/objednat-vstupenky/<id>/`, místa stejně jako u MDO. Když zbývá málo míst, web uvádí jejich počet v `data-tooltip`.
- Divadlo Broadway: tituly z `https://www.divadlo-broadway.cz/api/plays`, termíny ze stránek titulů na Ticketportalu
  (`preOrderLink`, `itemprop="startDate"`). Data o místech Ticketportal na přímý dotaz odmítá (`Unauthorized`),
  proto volná místa a ceny chybí. Tlačítko vede na stránku titulu s `?idp=<ID termínu>`, která otevře rovnou mapu sálu. Bez tlačítka „Koupit“ je termín vyprodaný nebo zrušený (podle vysvětlivky).
- Národní divadlo Praha: celá zveřejněná část sezóny je na stránce `https://www.narodni-divadlo.cz/cs/program` (stav ve
  `StateLabel`: „Posledních N vstupenek“, „Vyprodáno“, „Prodej nezahájen“; štítek „Zadáno“ se vynechává). Prodejní systém
  `online.colosseum.eu` (`mrsid=57`, cesta `/narodni-divadlo/standard/Hall/...`).
- Východočeské divadlo Pardubice: `https://www.vcd.cz/program/?month=M&year=R`, oddíly podle scén (Zájezd se vynechává),
  počet volných míst z popisku „zbývá N kusů“; školní představení („Rezervovat“) se vynechávají. Prodejní systém
  `online.colosseum.eu` (`mrsid=74`, cesta `/vychodoceske-divadlo-pardubice/standard/Hall/...`).
- Divadlo F. X. Šaldy Liberec: `https://www.saldovo-divadlo.cz/program` a dál odkazem na další měsíc (`/program/r/27-02--`),
  levý sloupec je Šaldovo divadlo, pravý Malé divadlo. Novější Colosseum jako u DJKT
  (`liberec-websale.colosseum.eu/Hall/Event?eventId=…&mrsid=100`).
- Horácké divadlo Jihlava: všechny zveřejněné měsíce jsou na stránce `https://www.hdj.cz/program` (datum bez roku, ten je
  v přepínači měsíců). Prodejní systém `vstupenky.hdj.cz` (`mrsid=1`, cesta `/horacke-divadlo-jihlava/standard/Hall/...`).
  Klub a některé akce na malé scéně nemají místenky, u nich je jen cena (`nonNumberedControlPrice`).
- Filtr měst: město je u divadla v `THEATRES` (`city`), scény mimo domovské město (JD: Český Krumlov, Hluboká,
  Třeboň, Blatná, Praha) se poznají podle názvu scény v `STAGE_CITIES`.
- Nenačtené sály DLB, Kalichu a ND se doplňují nejvýš po 60 za běh, VČD, DFXŠ a HDJ po 30 (`new_per_run`).
- Když se divadlu po sobě nenačte 5 sálů, zbytek se v daném běhu vynechá a do logu se napíše upozornění.
- Scénu u NDM a Hybernie program neuvádí, bere se z hlavičky mapy sálu (`hall-title-venue`) a ukládá
  do `seats.json`. Představení bez načtené mapy (vyprodaná, mimo prodej) proto scénu nemají.
- Divadlo Bolka Polívky (GoOut, pořadatel 164): program z `https://goout.net/services/entities/v2/schedules`
  (stejné API volá web divadla), místa podle cenových kategorií z `https://goout.net/services/feeder/v3/sales`
  (u každého místa `dealId` a `available`, až 20 prodejů jedním dotazem – proto se obnovují každou hodinu
  všechna). Skryté kategorie (přístavky, blokace) se nepočítají. Odkaz na popis vede na stránku
  představení na webu divadla, dohledanou podle data a času.
- Divadlo Husa na provázku a HaDivadlo (GoOut, společný pořadatel CED 121, rozlišené podle místa;
  Terén téhož pořadatele vynechán): stejné API jako DBP, odkaz na popis z `sourceUrls`. Prodávají bez
  místenek, takže GoOut počet volných míst neuvádí – jen vyprodáno a základní vstupné. Scény Husy
  (provázek.sál, provázek.sklep…) jsou z programu na webu `https://www.provazek.cz/program/RRRR-MM`
  (data Next.js ve stránce), spárované podle data a času.
- Tlačítko „Koupit vstupenky“ na webu posílá POST na `https://server.mdb.cz/hall` (`mrsid=1`, `eventid`).
  Session si pak pamatuje představení a `/mdb/standard/Hall/PrepareDetail` vrátí adresu sálu
  `Hall/Index/<id>/<token>`. Token je pro představení stálý, proto se ukládá do `hall_urls.json`.
- Tlačítko „Vstupenky“ na stránce v prohlížeči návštěvníka odešle stejný POST do nové záložky
  a po 2,5 s ji přepne na adresu sálu.

## Spuštění lokálně

```
python divadla_predprodej.py            # všechna budoucí představení v programu
python divadla_predprodej.py 2026-12    # konkrétní měsíc
```

Uložená data (`hall_urls.json`, `seats.json`, `programs.json`) jsou na domácím serveru
v `~/divadla-predprodej`; bez nich skript načte všechny sály znovu.

## Zveřejnění

Stránku každou hodinu přegeneruje domácí server: cron spouští `aktualizace.sh`, který stáhne
nový kód z `main`, spustí skript a hotovou stránku nahraje do větve `gh-pages` (jediný commit,
který se pokaždé přepíše). GitHub Pages zveřejňuje přímo tuto větev. Na serveru web NdB
neblokuje dotazy jako u GitHub Actions a data mezi běhy zůstávají na disku.

Ručně se běh spustí na serveru příkazem `~/divadla-predprodej/aktualizace.sh`. Výstup posledního
běhu je v `~/divadla-predprodej.log`, výsledek hlídá Healthchecks (adresa v `~/.hc-divadla`).
