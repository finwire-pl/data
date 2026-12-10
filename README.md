# Indeksy i szacunki finwire.pl

Historia indeksów finwire (`finwire_*`) i szacunków redakcji finwire.pl w plikach CSV: 134 indeksy (w tym prognozy i szacunki modeli: 18) oraz szacunki limitów i stawek na kolejny rok. Licencja [CC BY 4.0](LICENSE).

Każdy indeks ma na finwire.pl stronę z bieżącym odczytem, wykresem, metodą i źródłami. Cytując dane, linkuj do tej strony: adres jest w kolumnie `page_url` pliku `indeksy.csv` i w tabelach poniżej.

## Pliki

| Plik | Zawartość |
|---|---|
| [`indeksy.csv`](indeksy.csv) | katalog indeksów: nazwa po polsku i angielsku, jednostka, typ okresu, wersja metody, zakres historii, strona na finwire.pl, źródła |
| `indeksy/<id>.csv` | historia jednego indeksu: okres, wartość, wersja metody |
| [`szacunki/limity-na-przyszly-rok.csv`](szacunki/limity-na-przyszly-rok.csv) | limity i stawki na rok docelowy: szacunek z wzoru ustawowego, przedział 80%, etap, liczba z aktu po ogłoszeniu |
| [`szacunki/limity-na-przyszly-rok-sciezka.csv`](szacunki/limity-na-przyszly-rok-sciezka.csv) | jak zmieniał się nasz szacunek każdej pozycji w kolejnych dniach |
| [`szacunki/limity-na-przyszly-rok-trafnosc.csv`](szacunki/limity-na-przyszly-rok-trafnosc.csv) | szacunki z lat ubiegłych wobec liczby z aktu |
| [`SLOWNIK.md`](SLOWNIK.md) | słownik danych: kolumny, jednostki i okresy każdego pliku |
| [`datapackage.json`](datapackage.json) | opis plików w formacie Frictionless Data Package |
| [`CITATION.cff`](CITATION.cff) | dane do cytowania (przycisk "Cite this repository") |

CSV: UTF-8, separator przecinek, kropka dziesiętna, pierwszy wiersz to nagłówek, pusta komórka to brak wartości.

## Jak cytować

Redakcja finwire.pl, *nazwa indeksu*, adres strony indeksu, licencja CC BY 4.0.

Przykład: Redakcja finwire.pl, *Indeks zdolności kredytowej finwire*, https://finwire.pl/indeksy/zdolnosc-kredytowa, licencja CC BY 4.0.

W tekście online podaj link do strony indeksu na finwire.pl, nie tylko do repozytorium. W pracy dyplomowej dopisz okres odczytu z kolumny `period` i datę dostępu. Wartość policzona inną metodą ma wyższy numer w kolumnie `method_version`.

## Indeksy

### Kredyt

| Indeks | Plik | Jednostka | Okres | Historia |
|---|---|---|---|---|
| [Barometr kosztu kredytu finwire](https://finwire.pl/barometr-kosztu-kredytu-hipotecznego) | [`finwire_mortgage_cost_barometer.csv`](indeksy/finwire_mortgage_cost_barometer.csv) | zł/mies. | miesiąc | 2015-01 - 2026-12 |
| [Barometr kredytu hipotecznego finwire](https://finwire.pl/barometr-kredytu-hipotecznego) | [`finwire_mortgage_barometer.csv`](indeksy/finwire_mortgage_barometer.csv) | % | dzień | 2026-11-01 - 2026-12-10 |
| [Barometr zdolności kredytowej finwire](https://finwire.pl/barometr-zdolnosci-kredytowej) | [`finwire_borrowing_power_barometer.csv`](indeksy/finwire_borrowing_power_barometer.csv) | zł | miesiąc | 2015-01 - 2026-12 |
| [Indeks zdolności kredytowej finwire](https://finwire.pl/indeksy/zdolnosc-kredytowa) | [`finwire_credit_capacity_index.csv`](indeksy/finwire_credit_capacity_index.csv) | zł | miesiąc | 2026-11 - 2026-12 |
| [Licznik upadłości konsumenckich finwire](https://finwire.pl/upadlosc-konsumencka) | [`finwire_consumer_bankruptcies.csv`](indeksy/finwire_consumer_bankruptcies.csv) | upadłości | miesiąc | 2015-12 - 2026-09 |
| [Limit darmowej pożyczki finwire](https://finwire.pl/rankingi/pozyczki-pozabankowe) | [`finwire_free_loan_limit.csv`](indeksy/finwire_free_loan_limit.csv) | zł | dzień | 2026-11-28 - 2026-12-10 |
| [Mapa stresu kredytowego finwire](https://finwire.pl/mapa-stresu-kredytowego) | [`finwire_credit_stress_index.csv`](indeksy/finwire_credit_stress_index.csv) | % | dzień | 2026-10-30 - 2026-12-09 |
| [Oprocentowanie kart kredytowych finwire](https://finwire.pl/rankingi/karty-kredytowe) | [`finwire_credit_card_rate.csv`](indeksy/finwire_credit_card_rate.csv) | % | dzień | 2026-11-28 - 2026-12-10 |
| [Premia za stałą stopę finwire](https://finwire.pl/indeksy/ryzyko-raty) | [`finwire_fixed_rate_premium.csv`](indeksy/finwire_fixed_rate_premium.csv) | pkt proc. | dzień | 2026-11-02 - 2026-12-10 |
| [Prowizja kredytu firmowego finwire](https://finwire.pl/rankingi/pozyczki-firmowe) | [`finwire_business_loan_fee.csv`](indeksy/finwire_business_loan_fee.csv) | zł | dzień | 2026-11-28 - 2026-12-10 |
| [Przeciętny Polak finwire](https://finwire.pl/przecietny-polak) | [`finwire_average_pole.csv`](indeksy/finwire_average_pole.csv) | % pensji netto | miesiąc | 2025-08 - 2026-10 |
| [Ryzyko raty finwire](https://finwire.pl/indeksy/ryzyko-raty) | [`finwire_rate_risk_gauge.csv`](indeksy/finwire_rate_risk_gauge.csv) | % | dzień | 2008-01-31 - 2026-12-09 |
| [Stres kredytowy wyprzedzający finwire](https://finwire.pl/mapa-stresu-kredytowego#kredyty-zagrozone) | [`finwire_npl_forecast.csv`](indeksy/finwire_npl_forecast.csv) | % | miesiąc | 2021-06 - 2027-03 |
| [Wskaźnik rynku kredytów hipotecznych finwire](https://finwire.pl/wskaznik-rynku-kredytow) | [`finwire_credit_market_index.csv`](indeksy/finwire_credit_market_index.csv) | pkt | miesiąc | 2018-01 - 2026-10 |

### Oszczędności

| Indeks | Plik | Jednostka | Okres | Historia |
|---|---|---|---|---|
| [Barometr opłacalności lokat finwire](https://finwire.pl/barometr-oplacalnosci-lokat) | [`finwire_real_deposit_rate_barometer.csv`](indeksy/finwire_real_deposit_rate_barometer.csv) | pp | miesiąc | 2015-01 - 2026-11 |
| [Barometr siły nabywczej złotówki finwire](https://finwire.pl/barometr-sily-nabywczej-zlotowki) | [`finwire_purchasing_power_barometer.csv`](indeksy/finwire_purchasing_power_barometer.csv) | zł | miesiąc | 2020-12 - 2026-11 |
| [Emerytura do płacy finwire](https://finwire.pl/przecietna-emerytura) | [`finwire_pension_wage_ratio.csv`](indeksy/finwire_pension_wage_ratio.csv) | % | miesiąc | 2023-12 - 2026-10 |
| [Emerytura w Polsce wobec OECD finwire](https://finwire.pl/prognoza-emerytury) | [`finwire_oecd_pension_gap.csv`](indeksy/finwire_oecd_pension_gap.csv) | pkt proc. | rok | 2024 - 2024 |
| [Finwire Bondcast - oprocentowanie obligacji w kolejnym okresie](https://finwire.pl/obligacje-skarbowe/oprocentowanie-w-kolejnym-okresie) | [`finwire_bond_next_rate.csv`](indeksy/finwire_bond_next_rate.csv) | % | miesiąc | 2020-01 - 2026-12 |
| [Finwire Depocast - prognoza oprocentowania nowych lokat](https://finwire.pl/indeksy/prognoza-oprocentowania-lokat) | [`finwire_deposit_rate_forecast.csv`](indeksy/finwire_deposit_rate_forecast.csv) | % | miesiąc | 2021-11 - 2026-10 |
| [Indeks kont oszczędnościowych finwire](https://finwire.pl/indeksy/konta-oszczednosciowe) | [`finwire_savings_rate_index.csv`](indeksy/finwire_savings_rate_index.csv) | % | miesiąc | 2026-11 - 2026-12 |
| [Indeks lokat finwire](https://finwire.pl/indeksy/lokaty) | [`finwire_deposit_rate_index.csv`](indeksy/finwire_deposit_rate_index.csv) | % | miesiąc | 2026-10 - 2026-12 |
| [Indeks napływów do funduszy finwire](https://finwire.pl/fundusze-inwestycyjne) | [`finwire_fund_flows_index.csv`](indeksy/finwire_fund_flows_index.csv) | % | miesiąc | 2020-04 - 2026-10 |
| [Inflacja gospodarstw domowych finwire](https://finwire.pl/indeksy/inflacja-gospodarstw-domowych) | [`finwire_household_inflation_index.csv`](indeksy/finwire_household_inflation_index.csv) | % | miesiąc | 2018-01 - 2026-10 |
| [Koszt konta firmowego bez warunków finwire](https://finwire.pl/rankingi/konta-firmowe) | [`finwire_business_account_cost.csv`](indeksy/finwire_business_account_cost.csv) | zł/mies. | dzień | 2026-11-28 - 2026-12-10 |
| [Koszt konta osobistego wg finwire](https://finwire.pl/rankingi/konta-osobiste) | [`finwire_account_cost_index.csv`](indeksy/finwire_account_cost_index.csv) | zł | miesiąc | 2026-11 - 2026-12 |
| [Licznik instytucji z gwarancją BFG finwire](https://finwire.pl/indeksy) | [`finwire_bfg_guarantee_monitor.csv`](indeksy/finwire_bfg_guarantee_monitor.csv) | instytucji | dzień | 2021-04-01 - 2026-11-23 |
| [Licznik kar finwire](https://finwire.pl/indeksy) | [`finwire_bank_penalty_count.csv`](indeksy/finwire_bank_penalty_count.csv) | kar | miesiąc | 2026-10 - 2026-12 |
| [Licznik obligacji oszczędnościowych finwire](https://finwire.pl/obligacje-skarbowe) | [`finwire_savings_bond_sales.csv`](indeksy/finwire_savings_bond_sales.csv) | mld zł | miesiąc | 2015-12 - 2026-10 |
| [Premia obligacji skarbowych finwire](https://finwire.pl/indeksy/premia-obligacji-skarbowych) | [`finwire_retail_bond_premium.csv`](indeksy/finwire_retail_bond_premium.csv) | pkt proc. | miesiąc | 2026-10 - 2026-12 |
| [Premia za wybór lokaty finwire](https://finwire.pl/indeksy/lokaty) | [`finwire_deposit_choice_premium.csv`](indeksy/finwire_deposit_choice_premium.csv) | pkt proc. | miesiąc | 2026-10 - 2026-10 |
| [Prognoza emerytur finwire](https://finwire.pl/prognoza-emerytury) | [`finwire_pension_forecast.csv`](indeksy/finwire_pension_forecast.csv) | % | rok | 2026 - 2056 |
| [Realne oprocentowanie przeciętnej lokaty finwire](https://finwire.pl/indeksy/lokaty) | [`finwire_real_avg_deposit_rate.csv`](indeksy/finwire_real_avg_deposit_rate.csv) | pkt proc. | rok | 2005 - 2025 |
| [Realny zasiłek pielęgnacyjny finwire](https://finwire.pl/zasilek-pielegnacyjny) | [`finwire_care_benefit_real.csv`](indeksy/finwire_care_benefit_real.csv) | zł | miesiąc | 2019-11 - 2026-11 |
| [Realny zasiłek rodzinny finwire](https://finwire.pl/swiadczenia-rodzinne) | [`finwire_family_allowance_real.csv`](indeksy/finwire_family_allowance_real.csv) | zł | miesiąc | 2024-11 - 2026-11 |
| [Różnica OFE i subkonta ZUS finwire](https://finwire.pl/ofe) | [`finwire_ofe_vs_subaccount_10y.csv`](indeksy/finwire_ofe_vs_subaccount_10y.csv) | pp | półrocze | 2022-09 - 2026-09 |
| [Średnie konto PPK finwire](https://finwire.pl/kalkulatory/ppk) | [`finwire_ppk_avg_account.csv`](indeksy/finwire_ppk_avg_account.csv) | zł | miesiąc | 2021-10 - 2026-10 |
| [Średnie saldo IKE i IKZE finwire](https://finwire.pl/kalkulatory/ike-ikze) | [`finwire_ike_ikze_avg_balance.csv`](indeksy/finwire_ike_ikze_avg_balance.csv) | zł | półrocze | 2021-S1 - 2026-S1 |
| [Udział oszczędności pracujących finwire](https://finwire.pl/oszczednosci-polakow) | [`finwire_household_invested_share.csv`](indeksy/finwire_household_invested_share.csv) | % aktywów | kwartał | 2003-Q4 - 2026-Q2 |
| [Wypłaty na dzieci z ZUS finwire](https://finwire.pl/800-plus) | [`finwire_child_benefits_payout.csv`](indeksy/finwire_child_benefits_payout.csv) | mld zł | miesiąc | 2025-01 - 2026-10 |

### Mieszkania

| Indeks | Plik | Jednostka | Okres | Historia |
|---|---|---|---|---|
| [Barometr dostępności mieszkania finwire](https://finwire.pl/barometr-dostepnosci-mieszkania) | [`finwire_housing_affordability_barometer.csv`](indeksy/finwire_housing_affordability_barometer.csv) | m² | miesiąc | 2023-12 - 2026-12 |
| [Carry nieruchomości finwire](https://finwire.pl/indeksy/carry-nieruchomosci) | [`finwire_housing_carry.csv`](indeksy/finwire_housing_carry.csv) | pkt proc. | miesiąc | 2026-11 - 2026-12 |
| [Cena ciepła finwire](https://finwire.pl/indeksy/cena-ciepla) | [`finwire_heat_price.csv`](indeksy/finwire_heat_price.csv) | zł/kWh | dzień | 2026-12-09 - 2026-12-10 |
| [Cena węgla finwire](https://finwire.pl/cena-wegla) | [`finwire_coal_price_pl.csv`](indeksy/finwire_coal_price_pl.csv) | zł/t | rok | 2020 - 2025 |
| [Finwire Housecast](https://finwire.pl/prognoza-cen-mieszkan) | [`finwire_housing_valuation_gap.csv`](indeksy/finwire_housing_valuation_gap.csv) | % | kwartał | 2014-Q4 - 2026-Q2 |
| [Granica podatku od mieszkań finwire](https://finwire.pl/kalkulatory/podatek-od-nieruchomosci#przyszly-rok) | [`finwire_property_tax_cap.csv`](indeksy/finwire_property_tax_cap.csv) | zł/m² | rok | 2026-01 - 2026-07-28 |
| [Indeks cen miejsc postojowych finwire](https://finwire.pl/ceny-miejsc-postojowych) | [`finwire_dev_parking_price.csv`](indeksy/finwire_dev_parking_price.csv) | zł | tydzień | 2026-09-21 - 2026-12-07 |
| [Indeks cen transakcyjnych finwire](https://finwire.pl/raporty/indeks-cen-transakcyjnych) | [`finwire_rcn_price_index.csv`](indeksy/finwire_rcn_price_index.csv) | zł/m² | kwartał | 2025-Q4 - 2026-Q2 |
| [Indeks chłodu sezonu finwire](https://finwire.pl/sezon-grzewczy) | [`finwire_heating_season_index.csv`](indeksy/finwire_heating_season_index.csv) | indeks | dzień | 2026-09-16 - 2026-12-09 |
| [Indeks luki cenowej finwire](https://finwire.pl/indeksy/luka-cenowa) | [`finwire_price_gap_index.csv`](indeksy/finwire_price_gap_index.csv) | % | kwartał | 2025-Q4 - 2026-Q2 |
| [Indeks pozwoleń na budowę finwire](https://finwire.pl/pozwolenia-na-budowe) | [`finwire_housing_permits_index.csv`](indeksy/finwire_housing_permits_index.csv) | decyzji (12 mies.) | miesiąc | 2017-12 - 2026-11 |
| [Koszt budowy domu finwire](https://finwire.pl/koszt-budowy-domu) | [`finwire_house_build_cost.csv`](indeksy/finwire_house_build_cost.csv) | zł | kwartał | 2023-Q1 - 2026-Q4 |
| [Koszt sezonu grzewczego finwire](https://finwire.pl/sezon-grzewczy) | [`finwire_heating_season_cost.csv`](indeksy/finwire_heating_season_cost.csv) | zł/sezon | dzień | 2026-11-06 - 2026-11-23 |
| [Koszt życia w mieście finwire](https://finwire.pl/koszty-zycia) | [`finwire_city_cost_of_living.csv`](indeksy/finwire_city_cost_of_living.csv) | zł miesięcznie | miesiąc | 2026-11 - 2026-12 |
| [Mieszkania w limicie kredytu bez wkładu finwire](https://finwire.pl/kredyt-bez-wkladu-wlasnego) | [`finwire_rkm_offer_fit.csv`](indeksy/finwire_rkm_offer_fit.csv) | % | dzień | 2026-11-12 - 2026-12-10 |
| [Nożyce fiskalne gmin finwire](https://finwire.pl/najbogatsze-gminy#nozyce-fiskalne) | [`finwire_local_tax_squeeze.csv`](indeksy/finwire_local_tax_squeeze.csv) | % | rok | 2025 - 2026 |
| [Opłata za odpady finwire](https://finwire.pl/kalkulatory/oplata-za-smieci) | [`finwire_waste_fee_pl.csv`](indeksy/finwire_waste_fee_pl.csv) | zł/os./mies. | rok | 2020 - 2025 |
| [Premia za okolicę finwire](https://finwire.pl/ceny-mieszkan/warszawa#premia-za-okolice) | [`finwire_location_premium.csv`](indeksy/finwire_location_premium.csv) | % | kwartał | 2026-Q2 - 2026-Q2 |
| [Presja demograficzna na mieszkania finwire](https://finwire.pl/indeksy/presja-demograficzna) | [`finwire_housing_pressure.csv`](indeksy/finwire_housing_pressure.csv) | os. na 1 mieszkanie | rok | 2012 - 2025 |
| [Presja turystyczna finwire](https://finwire.pl/najem-krotkoterminowy) | [`finwire_tourism_pressure.csv`](indeksy/finwire_tourism_pressure.csv) | na 1000 mieszkańców | rok | 2023 - 2026 |
| [Próg wejścia finwire](https://finwire.pl/prog-wejscia) | [`finwire_entry_threshold_index.csv`](indeksy/finwire_entry_threshold_index.csv) | % | dzień | 2026-09-19 - 2026-12-10 |
| [Rabat podmiejski finwire](https://finwire.pl/najtansze-mieszkania-w-polsce#rabat-podmiejski) | [`finwire_suburban_discount.csv`](indeksy/finwire_suburban_discount.csv) | % | kwartał | 2023-Q4 - 2026-Q2 |
| [Rozstrzał cen gazu finwire](https://finwire.pl/ceny-gazu) | [`finwire_gas_region_spread.csv`](indeksy/finwire_gas_region_spread.csv) | zł/kWh | rok | 2020 - 2025 |
| [Sztywne koszty gospodarstwa finwire](https://finwire.pl/indeksy/sztywne-koszty-gospodarstwa) | [`finwire_fixed_cost_burden.csv`](indeksy/finwire_fixed_cost_burden.csv) | % | miesiąc | 2026-01 - 2026-12 |
| [Właściciele mieszkań z kredytem finwire](https://finwire.pl/ceny-mieszkan/europa) | [`finwire_eu_mortgaged_owners.csv`](indeksy/finwire_eu_mortgaged_owners.csv) | % właścicieli | rok | 2010 - 2025 |
| [Wskaźnik wypłat Czystego Powietrza finwire](https://finwire.pl/czyste-powietrze) | [`finwire_clean_air_payout_rate.csv`](indeksy/finwire_clean_air_payout_rate.csv) | % | tydzień | 2024-02-09 - 2026-12-04 |

### Rynek

| Indeks | Plik | Jednostka | Okres | Historia |
|---|---|---|---|---|
| [Akcyza w cenie papierosów finwire](https://finwire.pl/ceny-w-sklepach) | [`finwire_cigarette_excise_share.csv`](indeksy/finwire_cigarette_excise_share.csv) | % | rok | 2026 - 2026 |
| [Dług na osobę finwire](https://finwire.pl/dlug-publiczny) | [`finwire_public_debt_per_capita.csv`](indeksy/finwire_public_debt_per_capita.csv) | zł | miesiąc | 2011-01 - 2026-09 |
| [Dług Polski wobec progu 60% PKB finwire](https://finwire.pl/dlug-publiczny/europa) | [`finwire_eu_debt_threshold_gap.csv`](indeksy/finwire_eu_debt_threshold_gap.csv) | pkt proc. | kwartał | 2010-Q1 - 2026-Q2 |
| [Dochód gospodarstw w Polsce wobec UE finwire](https://finwire.pl/zarobki/europa) | [`finwire_eu_household_income_gap.csv`](indeksy/finwire_eu_household_income_gap.csv) | % UE | rok | 2011 - 2025 |
| [Dzienny indeks cen finwire](https://finwire.pl/dzienny-indeks-cen) | [`finwire_daily_price_index.csv`](indeksy/finwire_daily_price_index.csv) | indeks | dzień | 2026-11-13 - 2026-12-10 |
| [Finwire Fuelcast: cena autogazu LPG za 3 miesiące](https://finwire.pl/prognoza-cen-paliw) | [`finwire_fuelcast_lpg_3m.csv`](indeksy/finwire_fuelcast_lpg_3m.csv) | zł/l | dzień | 2026-11-29 - 2026-12-10 |
| [Finwire Fuelcast: cena benzyny 95 za 3 miesiące](https://finwire.pl/prognoza-cen-paliw) | [`finwire_fuelcast_pb95_3m.csv`](indeksy/finwire_fuelcast_pb95_3m.csv) | zł/l | dzień | 2026-11-29 - 2026-12-10 |
| [Finwire Fuelcast: cena oleju napędowego za 3 miesiące](https://finwire.pl/prognoza-cen-paliw) | [`finwire_fuelcast_diesel_3m.csv`](indeksy/finwire_fuelcast_diesel_3m.csv) | zł/l | dzień | 2026-11-29 - 2026-12-10 |
| [Finwire FXcast: zasięg kursu dolara w 3 miesiące](https://finwire.pl/prognoza-kursu-dolara) | [`finwire_fxcast_usd_3m.csv`](indeksy/finwire_fxcast_usd_3m.csv) | % | dzień | 2026-11-24 - 2026-12-09 |
| [Finwire FXcast: zasięg kursu euro w 3 miesiące](https://finwire.pl/prognoza-kursu-euro) | [`finwire_fxcast_eur_3m.csv`](indeksy/finwire_fxcast_eur_3m.csv) | % | dzień | 2026-11-24 - 2026-12-09 |
| [Finwire FXcast: zasięg kursu franka w 3 miesiące](https://finwire.pl/prognoza-kursu-franka) | [`finwire_fxcast_chf_3m.csv`](indeksy/finwire_fxcast_chf_3m.csv) | % | dzień | 2026-11-24 - 2026-12-09 |
| [Finwire FXcast: zasięg kursu funta w 3 miesiące](https://finwire.pl/prognoza-kursu-funta) | [`finwire_fxcast_gbp_3m.csv`](indeksy/finwire_fxcast_gbp_3m.csv) | % | dzień | 2026-11-24 - 2026-12-09 |
| [Finwire FXcast: zasięg kursu korony norweskiej w 3 miesiące](https://finwire.pl/prognoza-kursu-korony-norweskiej) | [`finwire_fxcast_nok_3m.csv`](indeksy/finwire_fxcast_nok_3m.csv) | % | dzień | 2026-11-24 - 2026-12-09 |
| [Finwire Hurtcast: benzyna 95](https://finwire.pl/hurtowe-ceny-paliw) | [`finwire_hurtcast_pb95.csv`](indeksy/finwire_hurtcast_pb95.csv) | zł/l | dzień | 2024-12-13 - 2026-12-11 |
| [Finwire Hurtcast: olej napędowy](https://finwire.pl/hurtowe-ceny-paliw) | [`finwire_hurtcast_diesel.csv`](indeksy/finwire_hurtcast_diesel.csv) | zł/l | dzień | 2024-12-13 - 2026-12-11 |
| [Finwire Nowcast](https://finwire.pl/nowcast) | [`finwire_nowcast.csv`](indeksy/finwire_nowcast.csv) | % | miesiąc | 2022-12 - 2026-12 |
| [Indeks cen ładowania finwire](https://finwire.pl/ceny-ladowania) | [`finwire_ev_charging_price_index.csv`](indeksy/finwire_ev_charging_price_index.csv) | zł/kWh | miesiąc | 2026-11 - 2026-12 |
| [Indeks ceny prądu finwire](https://finwire.pl/ceny-pradu-jutro) | [`finwire_power_price_index.csv`](indeksy/finwire_power_price_index.csv) | zł/MWh | dzień | 2024-07-01 - 2026-12-10 |
| [Indeks opłacalności rolnictwa finwire](https://finwire.pl/oplacalnosc-rolnictwa) | [`finwire_agri_profitability.csv`](indeksy/finwire_agri_profitability.csv) | pkt (100 = średnia 10 lat) | miesiąc | 2015-01 - 2026-10 |
| [Klin podatkowy w Polsce wobec OECD finwire](https://finwire.pl/zarobki/europa) | [`finwire_oecd_tax_wedge_gap.csv`](indeksy/finwire_oecd_tax_wedge_gap.csv) | pkt proc. | rok | 2000 - 2025 |
| [Koszt 100 km finwire](https://finwire.pl/koszt-auta) | [`finwire_car_cost_100km.csv`](indeksy/finwire_car_cost_100km.csv) | zł/100 km | dzień | 2025-11-05 - 2026-12-10 |
| [Koszyk zakupowy finwire](https://finwire.pl/ceny-w-sklepach) | [`finwire_shopping_basket_index.csv`](indeksy/finwire_shopping_basket_index.csv) | zł | miesiąc | 2018-01 - 2026-10 |
| [Kurs euro na tle roku finwire](https://finwire.pl/prognoza-kursu-euro) | [`finwire_eur_12m_percentile.csv`](indeksy/finwire_eur_12m_percentile.csv) | % | dzień | 2002-02-27 - 2026-12-09 |
| [Licznik długu USA finwire](https://finwire.pl/gospodarka-usa) | [`finwire_us_debt_per_second.csv`](indeksy/finwire_us_debt_per_second.csv) | USD/s | dzień | 2011-01-31 - 2026-12-08 |
| [Licznik doganiania UE finwire](https://finwire.pl/pkb-per-capita) | [`finwire_eu_convergence_years.csv`](indeksy/finwire_eu_convergence_years.csv) | lat | rok | 2005 - 2025 |
| [Licznik kwartałów bez recesji finwire](https://finwire.pl/pkb) | [`finwire_quarters_without_recession.csv`](indeksy/finwire_quarters_without_recession.csv) | kwartałów | kwartał | 2001-Q2 - 2026-Q3 |
| [LPG wobec benzyny finwire](https://finwire.pl/ceny-paliw#lpg) | [`finwire_lpg_share_pb95.csv`](indeksy/finwire_lpg_share_pb95.csv) | % ceny litra Pb95 | tydzień | 2005-01-03 - 2026-12-07 |
| [Luka cen paliw Polska-UE finwire](https://finwire.pl/ceny-paliw-w-europie) | [`finwire_eu_fuel_price_gap.csv`](indeksy/finwire_eu_fuel_price_gap.csv) | % średniej UE | tydzień | 2010-01-18 - 2026-12-07 |
| [Luka cen prądu Polska-UE finwire](https://finwire.pl/ceny-pradu-w-europie) | [`finwire_eu_power_price_gap.csv`](indeksy/finwire_eu_power_price_gap.csv) | % średniej UE | półrocze | 2017-S1 - 2026-S1 |
| [Luka inflacji Polska-UE finwire](https://finwire.pl/inflacja-w-europie) | [`finwire_eu_inflation_gap.csv`](indeksy/finwire_eu_inflation_gap.csv) | pkt proc. | miesiąc | 2000-12 - 2026-10 |
| [Luka prosumenta finwire](https://finwire.pl/rcem) | [`finwire_prosumer_gap.csv`](indeksy/finwire_prosumer_gap.csv) | % ceny 1 kWh z sieci | miesiąc | 2022-06 - 2026-10 |
| [Mnożnik bezrobocia młodych finwire](https://finwire.pl/bezrobocie-w-europie) | [`finwire_eu_youth_unemployment_ratio.csv`](indeksy/finwire_eu_youth_unemployment_ratio.csv) | razy | miesiąc | 2010-01 - 2026-10 |
| [Nasycenie ładowarkami finwire](https://finwire.pl/samochody-elektryczne) | [`finwire_ev_charging_coverage.csv`](indeksy/finwire_ev_charging_coverage.csv) | na 1000 aut BEV i PHEV | miesiąc | 2019-12 - 2026-11 |
| [Obłożenie ładowarek finwire](https://finwire.pl/oblozenie-ladowarek) | [`finwire_ev_charger_occupancy.csv`](indeksy/finwire_ev_charger_occupancy.csv) | % | tydzień | 2026-11-09 - 2026-11-30 |
| [Pensja nauczyciela na tle mediany finwire](https://finwire.pl/kalkulatory/zarobki-nauczyciel) | [`finwire_teacher_median_ratio.csv`](indeksy/finwire_teacher_median_ratio.csv) | % mediany | miesiąc | 2026-01 - 2026-06 |
| [Pensja w Polsce wobec średniej UE finwire](https://finwire.pl/zarobki/europa) | [`finwire_eu_net_wage_gap.csv`](indeksy/finwire_eu_net_wage_gap.csv) | % średniej UE | rok | 2013 - 2025 |
| [PIT na mieszkańca finwire](https://finwire.pl/najbogatsze-gminy#podatek-pit) | [`finwire_pit_per_capita.csv`](indeksy/finwire_pit_per_capita.csv) | zł | rok | 2022 - 2024 |
| [Pozycja stopy NBP finwire](https://finwire.pl/stopy-procentowe) | [`finwire_policy_rate_rank.csv`](indeksy/finwire_policy_rate_rank.csv) | miejsce | miesiąc | 2000-01 - 2026-12 |
| [Przyrost ładowarek finwire](https://finwire.pl/mapa-ladowarek) | [`finwire_ev_infrastructure_growth.csv`](indeksy/finwire_ev_infrastructure_growth.csv) | % | miesiąc | 2020-12 - 2026-11 |
| [Puls nowych firm finwire](https://finwire.pl/finanse-firmy) | [`finwire_new_companies_pulse.csv`](indeksy/finwire_new_companies_pulse.csv) | % r/r | miesiąc | 2024-11 - 2026-09 |
| [Puls rejestracji aut finwire](https://finwire.pl/rejestracje-samochodow) | [`finwire_car_registrations_pulse.csv`](indeksy/finwire_car_registrations_pulse.csv) | % | miesiąc | 2015-12 - 2026-10 |
| [Rating Polski finwire](https://finwire.pl/dlug-publiczny) | [`finwire_poland_rating.csv`](indeksy/finwire_poland_rating.csv) | stopnia | rok | 1995 - 2026 |
| [Realne płace w USA finwire](https://finwire.pl/gospodarka-usa) | [`finwire_us_real_wage_growth.csv`](indeksy/finwire_us_real_wage_growth.csv) | pkt proc. | miesiąc | 2011-01 - 2026-09 |
| [Ropa Brent w złotych finwire](https://finwire.pl/cena-ropy) | [`finwire_brent_pln.csv`](indeksy/finwire_brent_pln.csv) | zł za baryłkę | dzień | 2002-01-31 - 2026-12-08 |
| [Ropa w cenie benzyny finwire](https://finwire.pl/cena-ropy) | [`finwire_crude_share_pb95.csv`](indeksy/finwire_crude_share_pb95.csv) | % ceny litra | tydzień | 2005-01-03 - 2026-12-07 |
| [Różnica kosztu długu Polska-Niemcy finwire](https://finwire.pl/rentownosci-obligacji#roznica-polska-niemcy) | [`finwire_pl_de_yield_spread.csv`](indeksy/finwire_pl_de_yield_spread.csv) | pkt proc. | miesiąc | 2001-01 - 2026-10 |
| [Sprawność ładowarek finwire](https://finwire.pl/rankingi/sieci-ladowania) | [`finwire_ev_charger_reliability.csv`](indeksy/finwire_ev_charger_reliability.csv) | % | dzień | 2026-11-06 - 2026-12-09 |
| [Średnia składka na polisę na życie finwire](https://finwire.pl/ubezpieczenie-na-zycie) | [`finwire_life_avg_premium.csv`](indeksy/finwire_life_avg_premium.csv) | zł | kwartał | 2018-Q1 - 2026-Q3 |
| [Średnia składka OC finwire](https://finwire.pl/ubezpieczenia/srednia-cena-oc) | [`finwire_oc_avg_premium.csv`](indeksy/finwire_oc_avg_premium.csv) | zł | kwartał | 2017-Q4 - 2026-Q3 |
| [Ticker zmian ofert finwire](https://finwire.pl/zmiany-ofert) | [`finwire_offer_ticker.csv`](indeksy/finwire_offer_ticker.csv) | liczba | dzień | 2026-09-11 - 2026-12-09 |
| [Trafność prognoz finwire](https://finwire.pl/prognozy-dla-polski#trafnosc) | [`finwire_forecast_accuracy.csv`](indeksy/finwire_forecast_accuracy.csv) | pkt proc. | rok | 2012 - 2025 |
| [Udział elektryków w nowych autach finwire](https://finwire.pl/samochody-elektryczne) | [`finwire_ev_share_new_cars.csv`](indeksy/finwire_ev_share_new_cars.csv) | % | rok | 2013 - 2025 |
| [Udział marek z Chin finwire](https://finwire.pl/rejestracje-samochodow) | [`finwire_chinese_brands_share.csv`](indeksy/finwire_chinese_brands_share.csv) | % | miesiąc | 2023-01 - 2026-11 |
| [Udział odsetek w przychodach banków finwire](https://finwire.pl/bank) | [`finwire_bank_interest_share.csv`](indeksy/finwire_bank_interest_share.csv) | % | miesiąc | 2018-12 - 2026-09 |
| [Wskaźnik nowych firm finwire](https://finwire.pl/finanse-firmy) | [`finwire_new_business_ratio.csv`](indeksy/finwire_new_business_ratio.csv) | na 100 zamknięć | miesiąc | 2020-10 - 2026-09 |
| [Wskaźnik złoto do srebra finwire](https://finwire.pl/srebro) | [`finwire_gold_silver_ratio.csv`](indeksy/finwire_gold_silver_ratio.csv) | uncji srebra za uncję złota | miesiąc | 2002-01 - 2026-11 |
| [Wydatki gmin na mieszkańca finwire](https://finwire.pl/budzet-gminy) | [`finwire_gmina_spending_per_capita.csv`](indeksy/finwire_gmina_spending_per_capita.csv) | zł na mieszkańca | rok | 2024 - 2025 |
| [Zasięg ultraszybkich ładowarek finwire](https://finwire.pl/szybkie-ladowarki) | [`finwire_ev_fast_coverage.csv`](indeksy/finwire_ev_fast_coverage.csv) | % | dzień | 2026-12-10 - 2026-12-10 |
| [Zmiana średniej ceny złota finwire](https://finwire.pl/zloto) | [`finwire_gold_avg_change.csv`](indeksy/finwire_gold_avg_change.csv) | % | rok | 2014 - 2026 |

### Prawo

| Indeks | Plik | Jednostka | Okres | Historia |
|---|---|---|---|---|
| [Kalendarz zmian w finansach finwire](https://finwire.pl/kalendarz-zmian) | [`finwire_legal_calendar.csv`](indeksy/finwire_legal_calendar.csv) | liczba | dzień | 2026-11-01 - 2026-12-10 |
| [Limity na przyszły rok finwire](https://finwire.pl/indeksy/limity-na-przyszly-rok) | [`finwire_next_year_limits.csv`](indeksy/finwire_next_year_limits.csv) | % | dzień | 2026-06-30 - 2026-12-10 |
| [Mnożnik drugiego progu PIT finwire](https://finwire.pl/rozliczenie-pit#pit-w-liczbach) | [`finwire_pit_top_bracket_multiplier.csv`](indeksy/finwire_pit_top_bracket_multiplier.csv) | razy | rok | 2019 - 2024 |
| [Monitor ostrzeżeń KNF finwire](https://finwire.pl/ostrzezenia-knf) | [`finwire_knf_warnings_monitor.csv`](indeksy/finwire_knf_warnings_monitor.csv) | wpisów | tydzień | 2026-11-09 - 2026-11-30 |
| [Predykcja składki zdrowotnej finwire](https://finwire.pl/ubezpieczenie-zdrowotne) | [`finwire_health_contribution_forecast.csv`](indeksy/finwire_health_contribution_forecast.csv) | zł | kwartał | 2020-Q3 - 2027-Q1 |
| [Puls interpretacji podatkowych finwire](https://finwire.pl/rozliczenie-pit) | [`finwire_tax_rulings_pulse.csv`](indeksy/finwire_tax_rulings_pulse.csv) | interpretacji | tydzień | 2025-12-08 - 2026-11-30 |
| [Tydzień rodziny w opłacie miejscowej finwire](https://finwire.pl/oplaty-lokalne#oplata-miejscowa) | [`finwire_resort_fee_family_week.csv`](indeksy/finwire_resort_fee_family_week.csv) | zł | rok | 2027 - 2027 |
| [Wyroki dla kredytobiorców finwire](https://finwire.pl/wyroki-kredytowe) | [`finwire_borrower_win_share.csv`](indeksy/finwire_borrower_win_share.csv) | % | miesiąc | 2023-12 - 2026-11 |

### Zdrowie

| Indeks | Plik | Jednostka | Okres | Historia |
|---|---|---|---|---|
| [Indeks dostępności leczenia finwire](https://finwire.pl/kolejki-do-lekarzy) | [`finwire_care_access_index.csv`](indeksy/finwire_care_access_index.csv) | dni | miesiąc | 2026-11 - 2026-12 |

## Szacunki i prognozy

Indeksy, które są prognozą albo szacunkiem modelu (`kind` = `prognoza` w `indeksy.csv`):

- [Finwire Bondcast - oprocentowanie obligacji w kolejnym okresie](https://finwire.pl/obligacje-skarbowe/oprocentowanie-w-kolejnym-okresie) - [`indeksy/finwire_bond_next_rate.csv`](indeksy/finwire_bond_next_rate.csv)
- [Finwire Depocast - prognoza oprocentowania nowych lokat](https://finwire.pl/indeksy/prognoza-oprocentowania-lokat) - [`indeksy/finwire_deposit_rate_forecast.csv`](indeksy/finwire_deposit_rate_forecast.csv)
- [Finwire Fuelcast: cena autogazu LPG za 3 miesiące](https://finwire.pl/prognoza-cen-paliw) - [`indeksy/finwire_fuelcast_lpg_3m.csv`](indeksy/finwire_fuelcast_lpg_3m.csv)
- [Finwire Fuelcast: cena benzyny 95 za 3 miesiące](https://finwire.pl/prognoza-cen-paliw) - [`indeksy/finwire_fuelcast_pb95_3m.csv`](indeksy/finwire_fuelcast_pb95_3m.csv)
- [Finwire Fuelcast: cena oleju napędowego za 3 miesiące](https://finwire.pl/prognoza-cen-paliw) - [`indeksy/finwire_fuelcast_diesel_3m.csv`](indeksy/finwire_fuelcast_diesel_3m.csv)
- [Finwire FXcast: zasięg kursu dolara w 3 miesiące](https://finwire.pl/prognoza-kursu-dolara) - [`indeksy/finwire_fxcast_usd_3m.csv`](indeksy/finwire_fxcast_usd_3m.csv)
- [Finwire FXcast: zasięg kursu euro w 3 miesiące](https://finwire.pl/prognoza-kursu-euro) - [`indeksy/finwire_fxcast_eur_3m.csv`](indeksy/finwire_fxcast_eur_3m.csv)
- [Finwire FXcast: zasięg kursu franka w 3 miesiące](https://finwire.pl/prognoza-kursu-franka) - [`indeksy/finwire_fxcast_chf_3m.csv`](indeksy/finwire_fxcast_chf_3m.csv)
- [Finwire FXcast: zasięg kursu funta w 3 miesiące](https://finwire.pl/prognoza-kursu-funta) - [`indeksy/finwire_fxcast_gbp_3m.csv`](indeksy/finwire_fxcast_gbp_3m.csv)
- [Finwire FXcast: zasięg kursu korony norweskiej w 3 miesiące](https://finwire.pl/prognoza-kursu-korony-norweskiej) - [`indeksy/finwire_fxcast_nok_3m.csv`](indeksy/finwire_fxcast_nok_3m.csv)
- [Finwire Housecast](https://finwire.pl/prognoza-cen-mieszkan) - [`indeksy/finwire_housing_valuation_gap.csv`](indeksy/finwire_housing_valuation_gap.csv)
- [Finwire Hurtcast: benzyna 95](https://finwire.pl/hurtowe-ceny-paliw) - [`indeksy/finwire_hurtcast_pb95.csv`](indeksy/finwire_hurtcast_pb95.csv)
- [Finwire Hurtcast: olej napędowy](https://finwire.pl/hurtowe-ceny-paliw) - [`indeksy/finwire_hurtcast_diesel.csv`](indeksy/finwire_hurtcast_diesel.csv)
- [Finwire Nowcast](https://finwire.pl/nowcast) - [`indeksy/finwire_nowcast.csv`](indeksy/finwire_nowcast.csv)
- [Limity na przyszły rok finwire](https://finwire.pl/indeksy/limity-na-przyszly-rok) - [`indeksy/finwire_next_year_limits.csv`](indeksy/finwire_next_year_limits.csv)
- [Predykcja składki zdrowotnej finwire](https://finwire.pl/ubezpieczenie-zdrowotne) - [`indeksy/finwire_health_contribution_forecast.csv`](indeksy/finwire_health_contribution_forecast.csv)
- [Prognoza emerytur finwire](https://finwire.pl/prognoza-emerytury) - [`indeksy/finwire_pension_forecast.csv`](indeksy/finwire_pension_forecast.csv)
- [Stres kredytowy wyprzedzający finwire](https://finwire.pl/mapa-stresu-kredytowego#kredyty-zagrozone) - [`indeksy/finwire_npl_forecast.csv`](indeksy/finwire_npl_forecast.csv)

Limity na przyszły rok: szacunek każdej pozycji z wzoru ustawowego przed ogłoszeniem aktu, potem liczba z aktu. Plik ścieżki pokazuje, jak szacunek zmieniał się z nowymi danymi, plik trafności porównuje szacunki z lat ubiegłych z liczbą z aktu.

- [Wskaźnik waloryzacji emerytur i rent](https://finwire.pl/waloryzacja-emerytur) (`pension_indexation`)
- [Najniższa emerytura](https://finwire.pl/waloryzacja-emerytur) (`min_pension`)
- [Płaca minimalna](https://finwire.pl/placa-minimalna) (`min_wage`)
- [Minimalna stawka godzinowa](https://finwire.pl/placa-minimalna) (`min_hourly`)
- [Podstawa preferencyjnego ZUS](https://finwire.pl/kalkulatory/skladki-zus) (`zus_preferential_base`)
- [Prognozowane przeciętne wynagrodzenie](https://finwire.pl/stawki-i-limity) (`prognosed_wage`)
- [Limit wpłat na IKE](https://finwire.pl/kalkulatory/ike-ikze) (`ike`)
- [Limit wpłat na IKZE](https://finwire.pl/kalkulatory/ike-ikze) (`ikze`)
- [Limit IKZE dla prowadzących firmę](https://finwire.pl/kalkulatory/ike-ikze) (`ikze_self_employed`)
- [Limit 30-krotności składek ZUS](https://finwire.pl/kalkulatory/skladki-zus) (`pension_base_cap_30x`)
- [Podstawa pełnego ZUS przedsiębiorcy](https://finwire.pl/kalkulatory/skladki-zus) (`zus_full_base`)
- [Limit przychodów na ryczałcie](https://finwire.pl/kalkulatory/ryczalt-ewidencjonowany) (`ryczalt_limit`)
- [Limit małego podatnika CIT](https://finwire.pl/kalkulatory/jdg-czy-spolka) (`cit_small_taxpayer`)
- [Limit małego podatnika VAT](https://finwire.pl/stawki-i-limity) (`vat_small_taxpayer`)
- [Limit małego podatnika PIT](https://finwire.pl/kalkulatory/forma-opodatkowania) (`pit_small_taxpayer`)
- [Limit jednorazowej amortyzacji de minimis](https://finwire.pl/stawki-i-limity) (`depreciation_de_minimis`)
- [Próg pełnej księgowości](https://finwire.pl/kalkulatory/forma-opodatkowania) (`full_accounting_threshold`)
- [Próg wykroczenia skarbowego](https://finwire.pl/stawki-i-limity) (`kks_offence_threshold`)

## Dane przez API

Te same indeksy z bieżącym odczytem: [public API finwire.pl](https://public-api.finwire.pl) (`/v1/finwire-index/{id}`), serwer MCP i klient: [finwire-pl/api](https://github.com/finwire-pl/api).

## English

CSV history of finwire.pl indices (`finwire_*`) and finwire.pl estimates, licensed under [CC BY 4.0](LICENSE). Each index has a page on finwire.pl with the latest reading, chart, method and sources (`page_url` in `indeksy.csv`). When you cite the data, link to that page.

Files: `indeksy.csv` (index catalog with English names and descriptions), `indeksy/<id>.csv` (`period`, `value`, `method_version`), `szacunki/*.csv` (estimates of next-year statutory limits and rates, estimate path, track record). Column names are in English; the data dictionary is `SLOWNIK.md`, the machine-readable description is `datapackage.json`.

Cite as: Redakcja finwire.pl, *index name*, index page URL, CC BY 4.0.
