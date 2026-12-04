# Analýza online obsahu (Streamlit)

---

## 1. Základní informace

**Co aplikace je:** Jednoduchý webový přehled (dashboard) nad sloučenými daty z **Red Circle** (stažení podcastů) a **YouTube** (zhlédnutí videí). Lifetime data generuje `combine_usage_data.py` (typicky přes `scripts/update_all.py`); měsíční časové řady vznikají browser extrakcí.

**K čemu slouží:** Rychlý přehled využití obsahu podle epizod a pořadů, srovnání platforem, základní grafy a orientační **odhad návratnosti (ROI)** vůči **nákladům po rocích** (tabulka), **ochotě platit (WTP)** za jedno využití (stažení nebo zhlédnutí) a nově i **kumulativnímu vývoji ROI v čase**.

**Kdo je „uživatel“ v tomto dokumentu:** kdokoli, kdo si dashboard jen prohlíží (sekce 2), a správce, který aplikaci spouští nebo nasazuje (sekce 3).

---

## 2. Informace pro uživatele dashboardu

### 2.1 Levý panel – filtry

- **Pořad:** Výběr jednoho nebo více pořadů. Epizody bez přiřazeného pořadu se zobrazují jako **„Bez pořadu“**. Ve výchozím stavu jsou vybraná všechna pořady (celkový přehled).
- **Rok výkonu:** Kalendářní roky aktivity z měsíčních CSV (YouTube + Red Circle). Metriky a žebříčky ukazují **stažení a zhlédnutí, která nastala v zvolených letech**, ne lifetime ani rok vydání epizody. Výchozí = všechny dostupné roky v měsíčních datech. (Rok vydání filtrujte jen v sekci **NIPOS**.)
- **Vyhledání** v názvu pořadu / epizody.

### 2.2 Horní přehled – čísla (metriky)


| Ukazatel                       | Co znamená                                                                                                                                             |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Počet epizod**               | Kolik epizod (řádků) zůstane po filtru pořadu (a případném textovém hledání).                                                                          |
| **Celkem — Stažení**         | Součet **stažení** (Red Circle) za **vybrané roky výkonu** z měsíčních dat.                                                                            |
| **Celkem — Zhlédnutí**       | Součet **zhlédnutí** (YouTube) za **vybrané roky výkonu** z měsíčních dat.                                                                             |
| **Celkové využití**          | **Stažení + zhlédnutí** za vybrané roky výkonu: jedna jednotka = jedno stažení **nebo** jedno zhlédnutí.                                              |


U každé metriky je v aplikaci **nápověda** (ikona „?“ u hodnoty) se stejným vysvětlením.

### 2.3 ROI – odhad návratnosti

Pod přehledem je **jeden odhad ROI** podle **ochoty platit (WTP)** za jednotku využití (jedno stažení nebo jedno zhlédnutí):

- **WTP: 37 Kč na využití** – hodnota z [dotazníkového šetření VISK 2024](https://www.hodnota-knihovny.cz/wp-content/uploads/2025/01/infografika_audioknihy_2024_visk.pdf) (infografika audioknihy).

**Náklady ve jmenovateli** nejsou jedna pevná částka, ale součet z `**data/naklady.csv`** **jen za roky zvolené ve filtru roku výkonu**:

- za každý **vybraný uzavřený rok** (nižší než rok „posledního měsíce statistik“) se započítá **celá** roční částka z tabulky;
- pokud je ve výběru i **běžící stats-rok**, započítá se poměr **`(M − 1) / 12`**, kde **M** je číslo posledního měsíce v exportu (např. poslední měsíc **březen → M = 3** → náklady za **2** měsíce roku, tj. **2/12**; kompenzuje to situaci, kdy kalendář už pokročil o měsíc dál než kompletní statistiky).

**Poslední měsíc statistik** se bere z `**data/MKP Studio - YouTube měsíčně.csv`** (nejvyšší `Měsíc` ve formátu `YYYY-MM`), případně ze `**data/statistiky_meta.json**`. Měsíční soubor se připravuje **browser extrakcí z YouTube Studia** (ne z exportu „Data v grafu“, který obsahuje jen ~5 videí). Postup: `**scripts/Aktualizace.md**` (detail v `**Jak na aktualizaci statistiky podcastů.md**`).

**Vzorec ROI:**

`ROI = ((počet využití ve výběru × 37 Kč) − alokované náklady) ÷ alokované náklady`

kde **celkové náklady** organizace = výše popsaný součet z `naklady.csv` s poměrem **`(M−1)/12`** za běžící rok (**M** = poslední měsíc ve statistikách), a **alokované náklady** = celkové náklady × (**počet epizod ve filtru** ÷ **počet epizod v celém** statistickém souboru). Při výběru všech pořadů je podíl 100 % — ROI odpovídá celému portfoliu. (Alokace podle *podílu využití* by při stejném Kč/využití dávala pro každý neprázdný výběr stejné procento ROI; proto používáme podíl podle **počtu dílů**, aby se ROI mezi pořady lišilo podle toho, kolik využití připadá na „jeden díl“ výběru.)

**Jak číst výsledek:**


| ROI           | Význam                                                                      |
| ------------- | --------------------------------------------------------------------------- |
| **0 %**       | Přínos z využití je **roven** použitým nákladům (v tomto modelu „na nule“). |
| **Kladné %**  | Přínos **přesahuje** náklady.                                               |
| **Záporné %** | Náklady **nejsou** hodnotou využití pokryté.                                |


V aplikaci je u ROI **stručný popisek** (včetně poměru epizod, alokovaných Kč a odkazu na šetření) a rozbalovací **Rozpis nákladů**. Graf porovnává **hodnotu využití** (využití × 37 Kč) s **alokovanými náklady**. **Využití** v čitateli odpovídá **aktuálnímu filtru**; **náklady** v jmenovateli jsou **poměřené podle počtu epizod** ve výběru vůči celému souboru. Časová vazba nákladů na poslední měsíc ve statistikách zůstává – jde o orientační model, ne o účetní závěrku.

#### ROI v čase

Pod základní ROI metrikou je také **graf kumulativního ROI v čase**. Jeho smyslem je ukázat, jak se vybraný pilot nebo vybraný pořad postupně přibližuje k cíli **0 % ROI**, tedy k bodu, kdy odhadovaný přínos **dorovná** alokované náklady (návratnost nákladů). Cokoliv nad 0 % je přínos nad náklady; pod 0 % znamená, že náklady ještě nejsou pokryté.

Graf používá **stejný model jako statické ROI**:

- **WTP** zůstává **37 Kč / využití**
- **alokace nákladů** zůstává podle **podílu epizod ve filtru** vůči celému souboru
- **náklady v čase** se počítají stejnou prorací podle posledního měsíce

Po měsících se počítá:

`ROI_kumul(M) = ((kumulativní využití do měsíce M × 37 Kč) − alokované náklady do měsíce M) ÷ alokované náklady do měsíce M`

##### Jak vzniká kumulativní využití

- **YouTube**: skutečná měsíční data ze souboru `**data/MKP Studio - YouTube měsíčně.csv`**.
- **Red Circle**: skutečná měsíční data ze souboru `**data/MKP Studio - Red Circle měsíčně.csv`** (kalendářní měsíce z Episode Performance / API). Pokud tento soubor chybí, aplikace dočasně přiřadí lifetime stažení epizody k měsíci její publikace.

Na **posledním měsíci statistik** by kumulativní ROI mělo odpovídat souhrnnému ROI pro stejný filtr (stejné WTP, stejná alokace nákladů).

##### Jak se do toho promítají filtry

Stejně jako u statické metriky se i graf ROI v čase vztahuje k **aktuálnímu výběru pořadů** a **roku výkonu**:

- při výběru všech pořadů ukazuje křivku pro portfolio ve zvolených letech výkonu,
- při výběru jednoho pořadu ukazuje vývoj ROI jen pro tento pořad (stále jen ve zvolených letech),
- náklady jsou jen za vybrané roky výkonu a jsou **poměrně alokované** podle počtu epizod ve výběru (ne „skutečné náklady pořadu“).

Graf proto neslouží jako účetní evidence po měsících, ale jako **manažerský a orientační pohled na vývoj návratnosti** v čase při zachování stejného modelu, který používá hlavní ROI metrika.

Čísla se **mění podle filtrů v sidebaru** (pořad + **rok výkonu**) – metriky jsou součty **stažení a zhlédnutí v daných kalendářních letech** z měsíčních CSV (ne lifetime, ne rok vydání epizody). Rok vydání zůstává jen ve filtru sekce NIPOS.

### 2.4 Grafy a další části stránky

1. **Top epizody podle celkového využití** – Sloupcový graf nejúspěšnějších epizod (stažení + zhlédnutí). Posuvník mění počet epizod v žebříčku.
2. **Vztah mezi staženími a zhlédnutími** – Scatter graf: osy = stažení vs. zhlédnutí, bubliny velikost podle celkového využití; barva = pořad.
3. **Trend využití v čase** – Měsíční součty **YouTube zhlédnutí** a **Red Circle stažení** (dvě křivky). Defaultně jen měsíce s nenulovým využitím; volitelně i nuly.
4. **Rozdělení celkového využití podle zdroje** – Koláč s popisem zdroje: **Red Circle (stažení)** vs. **YouTube (zhlédnutí)**.
5. **Koncentrace využití** – jedna věta (kolik % využití pokryje top N epizod) + malý kumulativní graf s referencí 80 %. Konkrétní tituly řeší Top epizody a vhledy.
6. **Měsíční top epizoda** – výběr měsíce a žebříček epizod podle **celkového využití** (YouTube zhlédnutí + Red Circle stažení) v daném měsíci.
7. **Analytické vhledy a vyhledávání** – Tabulky TOP epizod a TOP pořadů. U epizod je sloupec **Ø zhlédnutí / měsíc** (lifetime YouTube ÷ měsíce od vydání; nové díly mohou mít vyšší průměr kvůli startu). U pořadů **Ø zhlédnutí / epizoda** a podíl. V sidebaru lze vyhledat konkrétní pořad nebo epizodu/díl.
8. **Průměrná zhlédnutí na epizodu v čase** – kumulativní průměr YouTube zhlédnutí pořadu: zhlédnutí do měsíce M ÷ počet epizod **vydaných do M**. Lifetime průměr v tabulce pořadů = lifetime zhlédnutí ÷ počet epizod (intenzita na díl vs. celkový objem). Měsíc vydání bere `Datum_publikování`; když chybí, první měsíc s nenulovým zhlédnutím v `YouTube měsíčně.csv`. Po aktualizaci měsíčních dat se křivka posune automaticky.
9. **NIPOS** – tabulka epizod s filtrem **roku vydání** (YouTube → jinak Red Circle) a **délky záznamu** (minuty, jen YouTube). **Zhlédnutí** / **stažení** v tabulce = výkon za roky zvolené v sidebaru (měsíční data).

Grafy jsou interaktivní (tooltip po najetí myší). U tabulek lze v rozhraní Streamlit často data zkopírovat nebo stáhnout (záleží na verzi prohlížeče a Streamlitu).

---

## 3. Technické informace (spuštění, data, řešení problémů)

### 3.1 Požadavky

Python balíčky jsou uvedeny v `**requirements.txt`** (mimo jiné `streamlit`, `pandas`, `altair`, `numpy`). Jednorázově vytvořte lokální prostředí:

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

(Nepoužívejte systémové `pip3 install` — Homebrew Python to blokuje jako „externally-managed-environment“.)

### 3.2 Spuštění lokálně

Z kořene projektu (složka se `streamlit_media_analytics.py`):

```bash
./run_media_analytics.sh
```

(preferuje `.venv/bin/python`). Případně:

```bash
.venv/bin/python -m streamlit run streamlit_media_analytics.py
```

Aplikace běží typicky na `http://localhost:8501`.

**Poznámka:** Aplikaci je nutné spouštět přes Streamlit (`streamlit run`), ne přímo `python3 streamlit_media_analytics.py` bez runtime Streamlitu. Systémové `python3 -m streamlit` funguje jen pokud máte streamlit v `.venv` nebo jinde nainstalovaný.

### 3.3 Datové soubory


| Soubor                                      | Účel                                                                                                                                                     |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `**data/MKP Studio - statistika.csv`**      | Hlavní přehled epizod (generuje `combine_usage_data.py`).                                                                                                |
| `**data/MKP Studio - YouTube měsíčně.csv**` | Měsíční zhlédnutí + **poslední měsíc** pro náklady (`statistiky_meta.json`). Browser extrakce ze Studia; ROI v čase, trend, měsíční top. |
| `**data/MKP Studio - Red Circle měsíčně.csv**` | Měsíční stažení (browser extrakce z RC Episode Performance, All time + Month); ROI v čase, trend, měsíční top. |
| `**data/naklady.csv`**                      | Sloupce `**rok**`, `**naklady_Kc**` – roční náklady (minulé uzavřené roky celé částky; u běžícího roku plán za 12 měsíců, v ROI se krátí poměrem **`(M−1)/12`**). |
| `**data/statistiky_meta.json**`             | **Poslední měsíc** statistik (`posledni_mesic_statistik`, `YYYY-MM`) a zdroj (`zdroj`, typicky `youtube_studio_browser_extract_…`). |
| `**data/yt_monthly_desc_raw.json`**, `**asc_raw.json**` | Mezikrok browser extrakce YouTube; vstup pro `scripts/build_yt_monthly_csv.py` / `update_all.py`. |


Struktura hlavního statistického CSV: sloupce `PodcastName`, `Epizoda`, `Datum_publikování`, `YouTube_Zhlédnutí`, `RedCircle_Downloads`, `Celkové_využití` (podrobnosti v `**Jak na aktualizaci statistiky podcastů.md`**).

**Příklad `naklady.csv`:**

```csv
rok,naklady_Kc
2023,30000
2024,200000
2025,800000
2026,800000
```

### 3.4 Aktualizace dat

**Checklist:** `scripts/Aktualizace.md` (≈15–20 min). Detail: `Jak na aktualizaci statistiky podcastů.md`.

1. Exporty lifetime do `data/` (YT **Data v tabulce**, RC **EpisodePerformanceReport**)
2. Browser skripty v DevTools: `scripts/rc_monthly_browser_extract.js`, `scripts/yt_monthly_browser_extract.js` (DESC + ASC)
3. Jeden příkaz:

```bash
python3 scripts/update_all.py
```

4. F5 ve Streamlitu

**Nepoužívejte** export „Data v grafu.csv“ pro měsíční data — obsahuje jen ~5 videí.

### 3.5 Řešení problémů


| Problém                        | Postup                                                                                                                      |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| `command not found: streamlit` | `./run_media_analytics.sh` nebo `.venv/bin/python -m streamlit run streamlit_media_analytics.py` |
| `No module named 'streamlit'` / `pandas` / `externally-managed-environment` | `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt` (ne systémový `pip3`) |
| CSV nebyl nalezen              | Zkontrolujte existenci složky `**data/**` a souboru `**MKP Studio - statistika.csv**` přesně s tímto názvem (včetně mezer). |
| ROI se nezobrazí               | Doplňte `**data/naklady.csv**` a měsíční soubory. Postup: `**scripts/Aktualizace.md**`. |
| Prázdná nebo stará data        | `python3 scripts/update_all.py` (po exportech + browser skriptech), pak F5. |


### 3.6 Poznámky k chování aplikace

- Načtená data jsou v Streamlitu **cachovaná** – po změně CSV může být potřeba obnovit stránku nebo v menu „Rerun“.
- ROI a všechny součty respektují **aktuální výběr v levém filtru** (pořad + rok výkonu).

---

*Projekt: MKP Studio – analýza online obsahu (Red Circle + YouTube).*