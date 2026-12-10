# Słownik danych

Kolumny, jednostki i okresy plików repozytorium. Liczby z kropką dziesiętną, bez separatora tysięcy; pusta komórka to brak wartości. Nazwy kolumn są po angielsku.

## `indeksy.csv`

Katalog: jeden wiersz na indeks z historią w repozytorium.

| Kolumna | Typ | Opis |
|---|---|---|
| `id` | tekst | identyfikator `finwire_*`, ten sam w nazwie pliku historii i w API |
| `name_pl` | tekst | nazwa indeksu |
| `name_en` | tekst | nazwa po angielsku |
| `short_name_pl` | tekst | krótka nazwa do tabel |
| `group` | tekst | grupa: `kredyt`, `oszczednosci`, `mieszkania`, `rynek`, `prawo`, `zdrowie` |
| `kind` | tekst | `indeks` (odczyt z danych) albo `prognoza` (prognoza lub szacunek modelu) |
| `unit` | tekst | jednostka wartości (tabela jednostek niżej) |
| `unit_label` | tekst | jednostka wyświetlana na stronie, gdy inna niż wynika z `unit` |
| `precision` | liczba całkowita | liczba miejsc po przecinku na stronie |
| `period_type` | tekst | typ okresu (tabela okresów niżej) |
| `method_version` | liczba całkowita | bieżąca wersja metody |
| `first_period` | tekst | pierwszy okres w pliku historii |
| `last_period` | tekst | ostatni okres w pliku historii |
| `points` | liczba całkowita | liczba wierszy w pliku historii |
| `file` | tekst | ścieżka pliku historii |
| `page_url` | URL | strona indeksu na finwire.pl: bieżący odczyt, wykres, metoda, źródła |
| `methodology_url` | URL | opis metody |
| `description_pl` | tekst | opis indeksu |
| `description_en` | tekst | opis po angielsku |
| `sources` | tekst | źródła danych wejściowych, rozdzielone ` | ` |
| `source_urls` | tekst | adresy źródeł w tej samej kolejności, rozdzielone ` | ` (puste, gdy źródło nie ma adresu) |

## `indeksy/<id>.csv`

Historia jednego indeksu, rosnąco po okresie.

| Kolumna | Typ | Opis |
|---|---|---|
| `period` | tekst | okres odczytu w formacie typu okresu indeksu |
| `value` | liczba | wartość indeksu w jednostce indeksu |
| `method_version` | liczba całkowita | wersja metody, którą policzono wartość |

### Typy okresu

| `period_type` | Okres | Format `period` |
|---|---|---|
| `day` | dzień | `RRRR-MM-DD` |
| `week` | tydzień | `RRRR-MM-DD` (dzień odczytu tygodniowego) |
| `month` | miesiąc | `RRRR-MM` |
| `quarter` | kwartał | `RRRR-Qn` |
| `halfyear` | półrocze | `RRRR-S1`, `RRRR-S2` albo miesiąc odczytu `RRRR-MM` |
| `year` | rok | `RRRR` |

### Jednostki

| `unit` | Skrót | Znaczenie |
|---|---|---|
| `percent` | % | procent |
| `pp` | pp | punkty procentowe |
| `pln` | zł | złote |
| `pln_m2` | zł/m² | złote za metr kwadratowy |
| `m2` | m² | metry kwadratowe |
| `index` | indeks | liczba bez jednostki (indeks, relacja) |
| `points` | pkt | punkty skali indeksu |
| `count` | liczba | liczba (sztuki, zdarzenia, lata) |

### Pliki indeksów

| Plik | Indeks | Jednostka | Okres | Metoda |
|---|---|---|---|---|
| [`finwire_account_cost_index.csv`](indeksy/finwire_account_cost_index.csv) | [Koszt konta osobistego wg finwire](https://finwire.pl/rankingi/konta-osobiste) | zł | miesiąc | [v1](https://finwire.pl/rankingi/konta-osobiste#koszt-konta) |
| [`finwire_agri_profitability.csv`](indeksy/finwire_agri_profitability.csv) | [Indeks opłacalności rolnictwa finwire](https://finwire.pl/oplacalnosc-rolnictwa) | pkt (100 = średnia 10 lat) | miesiąc | [v1](https://finwire.pl/oplacalnosc-rolnictwa#metodologia) |
| [`finwire_average_pole.csv`](indeksy/finwire_average_pole.csv) | [Przeciętny Polak finwire](https://finwire.pl/przecietny-polak) | % pensji netto | miesiąc | [v1](https://finwire.pl/przecietny-polak#metoda) |
| [`finwire_bank_interest_share.csv`](indeksy/finwire_bank_interest_share.csv) | [Udział odsetek w przychodach banków finwire](https://finwire.pl/bank) | % | miesiąc | [v1](https://finwire.pl/bank#ile-zarabiaja-banki) |
| [`finwire_bank_penalty_count.csv`](indeksy/finwire_bank_penalty_count.csv) | [Licznik kar finwire](https://finwire.pl/indeksy) | kar | miesiąc | [v1](https://finwire.pl/bank) |
| [`finwire_bfg_guarantee_monitor.csv`](indeksy/finwire_bfg_guarantee_monitor.csv) | [Licznik instytucji z gwarancją BFG finwire](https://finwire.pl/indeksy) | instytucji | dzień | [v1](https://finwire.pl/rankingi/lokaty#gwarancja-bfg) |
| [`finwire_bond_next_rate.csv`](indeksy/finwire_bond_next_rate.csv) | [Finwire Bondcast - oprocentowanie obligacji w kolejnym okresie](https://finwire.pl/obligacje-skarbowe/oprocentowanie-w-kolejnym-okresie) | % | miesiąc | [v1](https://finwire.pl/obligacje-skarbowe/oprocentowanie-w-kolejnym-okresie#metoda) |
| [`finwire_borrower_win_share.csv`](indeksy/finwire_borrower_win_share.csv) | [Wyroki dla kredytobiorców finwire](https://finwire.pl/wyroki-kredytowe) | % | miesiąc | [v1](https://finwire.pl/wyroki-kredytowe#metoda) |
| [`finwire_borrowing_power_barometer.csv`](indeksy/finwire_borrowing_power_barometer.csv) | [Barometr zdolności kredytowej finwire](https://finwire.pl/barometr-zdolnosci-kredytowej) | zł | miesiąc | [v1](https://finwire.pl/barometr-zdolnosci-kredytowej#metodologia) |
| [`finwire_brent_pln.csv`](indeksy/finwire_brent_pln.csv) | [Ropa Brent w złotych finwire](https://finwire.pl/cena-ropy) | zł za baryłkę | dzień | [v1](https://finwire.pl/cena-ropy#metoda) |
| [`finwire_business_account_cost.csv`](indeksy/finwire_business_account_cost.csv) | [Koszt konta firmowego bez warunków finwire](https://finwire.pl/rankingi/konta-firmowe) | zł/mies. | dzień | [v1](https://finwire.pl/rankingi/konta-firmowe#warstwa-rynku) |
| [`finwire_business_loan_fee.csv`](indeksy/finwire_business_loan_fee.csv) | [Prowizja kredytu firmowego finwire](https://finwire.pl/rankingi/pozyczki-firmowe) | zł | dzień | [v1](https://finwire.pl/rankingi/pozyczki-firmowe#warstwa-rynku) |
| [`finwire_car_cost_100km.csv`](indeksy/finwire_car_cost_100km.csv) | [Koszt 100 km finwire](https://finwire.pl/koszt-auta) | zł/100 km | dzień | [v1](https://finwire.pl/koszt-auta#metoda) |
| [`finwire_car_registrations_pulse.csv`](indeksy/finwire_car_registrations_pulse.csv) | [Puls rejestracji aut finwire](https://finwire.pl/rejestracje-samochodow) | % | miesiąc | [v1](https://finwire.pl/rejestracje-samochodow#metoda) |
| [`finwire_care_access_index.csv`](indeksy/finwire_care_access_index.csv) | [Indeks dostępności leczenia finwire](https://finwire.pl/kolejki-do-lekarzy) | dni | miesiąc | [v1](https://finwire.pl/kolejki-do-lekarzy#metoda) |
| [`finwire_care_benefit_real.csv`](indeksy/finwire_care_benefit_real.csv) | [Realny zasiłek pielęgnacyjny finwire](https://finwire.pl/zasilek-pielegnacyjny) | zł | miesiąc | [v1](https://finwire.pl/zasilek-pielegnacyjny#realna-wartosc) |
| [`finwire_child_benefits_payout.csv`](indeksy/finwire_child_benefits_payout.csv) | [Wypłaty na dzieci z ZUS finwire](https://finwire.pl/800-plus) | mld zł | miesiąc | [v1](https://finwire.pl/800-plus#w-liczbach) |
| [`finwire_chinese_brands_share.csv`](indeksy/finwire_chinese_brands_share.csv) | [Udział marek z Chin finwire](https://finwire.pl/rejestracje-samochodow) | % | miesiąc | [v1](https://finwire.pl/rejestracje-samochodow#marki) |
| [`finwire_cigarette_excise_share.csv`](indeksy/finwire_cigarette_excise_share.csv) | [Akcyza w cenie papierosów finwire](https://finwire.pl/ceny-w-sklepach) | % | rok | [v1](https://finwire.pl/ceny-w-sklepach#akcyza) |
| [`finwire_city_cost_of_living.csv`](indeksy/finwire_city_cost_of_living.csv) | [Koszt życia w mieście finwire](https://finwire.pl/koszty-zycia) | zł miesięcznie | miesiąc | [v1](https://finwire.pl/koszty-zycia#metoda) |
| [`finwire_clean_air_payout_rate.csv`](indeksy/finwire_clean_air_payout_rate.csv) | [Wskaźnik wypłat Czystego Powietrza finwire](https://finwire.pl/czyste-powietrze) | % | tydzień | [v1](https://finwire.pl/czyste-powietrze#metoda) |
| [`finwire_coal_price_pl.csv`](indeksy/finwire_coal_price_pl.csv) | [Cena węgla finwire](https://finwire.pl/cena-wegla) | zł/t | rok | [v1](https://finwire.pl/cena-wegla#jak-liczymy) |
| [`finwire_consumer_bankruptcies.csv`](indeksy/finwire_consumer_bankruptcies.csv) | [Licznik upadłości konsumenckich finwire](https://finwire.pl/upadlosc-konsumencka) | upadłości | miesiąc | [v1](https://finwire.pl/upadlosc-konsumencka#ile-upadlosci) |
| [`finwire_credit_capacity_index.csv`](indeksy/finwire_credit_capacity_index.csv) | [Indeks zdolności kredytowej finwire](https://finwire.pl/indeksy/zdolnosc-kredytowa) | zł | miesiąc | [v1](https://finwire.pl/indeksy/zdolnosc-kredytowa#metoda) |
| [`finwire_credit_card_rate.csv`](indeksy/finwire_credit_card_rate.csv) | [Oprocentowanie kart kredytowych finwire](https://finwire.pl/rankingi/karty-kredytowe) | % | dzień | [v1](https://finwire.pl/rankingi/karty-kredytowe#warstwa-rynku) |
| [`finwire_credit_market_index.csv`](indeksy/finwire_credit_market_index.csv) | [Wskaźnik rynku kredytów hipotecznych finwire](https://finwire.pl/wskaznik-rynku-kredytow) | pkt | miesiąc | [v2](https://finwire.pl/wskaznik-rynku-kredytow#metodologia) |
| [`finwire_credit_stress_index.csv`](indeksy/finwire_credit_stress_index.csv) | [Mapa stresu kredytowego finwire](https://finwire.pl/mapa-stresu-kredytowego) | % | dzień | [v1](https://finwire.pl/mapa-stresu-kredytowego#metodologia) |
| [`finwire_crude_share_pb95.csv`](indeksy/finwire_crude_share_pb95.csv) | [Ropa w cenie benzyny finwire](https://finwire.pl/cena-ropy) | % ceny litra | tydzień | [v1](https://finwire.pl/cena-ropy#metoda) |
| [`finwire_daily_price_index.csv`](indeksy/finwire_daily_price_index.csv) | [Dzienny indeks cen finwire](https://finwire.pl/dzienny-indeks-cen) | indeks | dzień | [v1](https://finwire.pl/dzienny-indeks-cen#metoda) |
| [`finwire_deposit_choice_premium.csv`](indeksy/finwire_deposit_choice_premium.csv) | [Premia za wybór lokaty finwire](https://finwire.pl/indeksy/lokaty) | pkt proc. | miesiąc | [v1](https://finwire.pl/indeksy/lokaty#premia-za-wybor-lokaty) |
| [`finwire_deposit_rate_forecast.csv`](indeksy/finwire_deposit_rate_forecast.csv) | [Finwire Depocast - prognoza oprocentowania nowych lokat](https://finwire.pl/indeksy/prognoza-oprocentowania-lokat) | % | miesiąc | [v1](https://finwire.pl/indeksy/prognoza-oprocentowania-lokat#metoda) |
| [`finwire_deposit_rate_index.csv`](indeksy/finwire_deposit_rate_index.csv) | [Indeks lokat finwire](https://finwire.pl/indeksy/lokaty) | % | miesiąc | [v1](https://finwire.pl/indeksy/lokaty#metoda) |
| [`finwire_dev_parking_price.csv`](indeksy/finwire_dev_parking_price.csv) | [Indeks cen miejsc postojowych finwire](https://finwire.pl/ceny-miejsc-postojowych) | zł | tydzień | [v1](https://finwire.pl/ceny-miejsc-postojowych#metoda) |
| [`finwire_entry_threshold_index.csv`](indeksy/finwire_entry_threshold_index.csv) | [Próg wejścia finwire](https://finwire.pl/prog-wejscia) | % | dzień | [v2](https://finwire.pl/prog-wejscia#metodologia) |
| [`finwire_eu_convergence_years.csv`](indeksy/finwire_eu_convergence_years.csv) | [Licznik doganiania UE finwire](https://finwire.pl/pkb-per-capita) | lat | rok | [v1](https://finwire.pl/pkb-per-capita#metoda) |
| [`finwire_eu_debt_threshold_gap.csv`](indeksy/finwire_eu_debt_threshold_gap.csv) | [Dług Polski wobec progu 60% PKB finwire](https://finwire.pl/dlug-publiczny/europa) | pkt proc. | kwartał | [v1](https://finwire.pl/dlug-publiczny/europa#metoda) |
| [`finwire_eu_fuel_price_gap.csv`](indeksy/finwire_eu_fuel_price_gap.csv) | [Luka cen paliw Polska-UE finwire](https://finwire.pl/ceny-paliw-w-europie) | % średniej UE | tydzień | [v1](https://finwire.pl/ceny-paliw-w-europie#metoda) |
| [`finwire_eu_household_income_gap.csv`](indeksy/finwire_eu_household_income_gap.csv) | [Dochód gospodarstw w Polsce wobec UE finwire](https://finwire.pl/zarobki/europa) | % UE | rok | [v1](https://finwire.pl/zarobki/europa#dochod-gospodarstwa) |
| [`finwire_eu_inflation_gap.csv`](indeksy/finwire_eu_inflation_gap.csv) | [Luka inflacji Polska-UE finwire](https://finwire.pl/inflacja-w-europie) | pkt proc. | miesiąc | [v1](https://finwire.pl/inflacja-w-europie#metoda) |
| [`finwire_eu_mortgaged_owners.csv`](indeksy/finwire_eu_mortgaged_owners.csv) | [Właściciele mieszkań z kredytem finwire](https://finwire.pl/ceny-mieszkan/europa) | % właścicieli | rok | [v1](https://finwire.pl/ceny-mieszkan/europa#wlasne-mieszkanie) |
| [`finwire_eu_net_wage_gap.csv`](indeksy/finwire_eu_net_wage_gap.csv) | [Pensja w Polsce wobec średniej UE finwire](https://finwire.pl/zarobki/europa) | % średniej UE | rok | [v1](https://finwire.pl/zarobki/europa#metoda) |
| [`finwire_eu_power_price_gap.csv`](indeksy/finwire_eu_power_price_gap.csv) | [Luka cen prądu Polska-UE finwire](https://finwire.pl/ceny-pradu-w-europie) | % średniej UE | półrocze | [v1](https://finwire.pl/ceny-pradu-w-europie#metoda) |
| [`finwire_eu_youth_unemployment_ratio.csv`](indeksy/finwire_eu_youth_unemployment_ratio.csv) | [Mnożnik bezrobocia młodych finwire](https://finwire.pl/bezrobocie-w-europie) | razy | miesiąc | [v1](https://finwire.pl/bezrobocie-w-europie#metoda) |
| [`finwire_eur_12m_percentile.csv`](indeksy/finwire_eur_12m_percentile.csv) | [Kurs euro na tle roku finwire](https://finwire.pl/prognoza-kursu-euro) | % | dzień | [v1](https://finwire.pl/prognoza-kursu-euro#ostatnie-miesiace) |
| [`finwire_ev_charger_occupancy.csv`](indeksy/finwire_ev_charger_occupancy.csv) | [Obłożenie ładowarek finwire](https://finwire.pl/oblozenie-ladowarek) | % | tydzień | [v2](https://finwire.pl/oblozenie-ladowarek#metoda) |
| [`finwire_ev_charger_reliability.csv`](indeksy/finwire_ev_charger_reliability.csv) | [Sprawność ładowarek finwire](https://finwire.pl/rankingi/sieci-ladowania) | % | dzień | [v1](https://finwire.pl/rankingi/sieci-ladowania#jak-liczymy) |
| [`finwire_ev_charging_coverage.csv`](indeksy/finwire_ev_charging_coverage.csv) | [Nasycenie ładowarkami finwire](https://finwire.pl/samochody-elektryczne) | na 1000 aut BEV i PHEV | miesiąc | [v1](https://finwire.pl/samochody-elektryczne#ladowarki) |
| [`finwire_ev_charging_price_index.csv`](indeksy/finwire_ev_charging_price_index.csv) | [Indeks cen ładowania finwire](https://finwire.pl/ceny-ladowania) | zł/kWh | miesiąc | [v1](https://finwire.pl/ceny-ladowania#metoda) |
| [`finwire_ev_fast_coverage.csv`](indeksy/finwire_ev_fast_coverage.csv) | [Zasięg ultraszybkich ładowarek finwire](https://finwire.pl/szybkie-ladowarki) | % | dzień | [v1](https://finwire.pl/szybkie-ladowarki#metoda) |
| [`finwire_ev_infrastructure_growth.csv`](indeksy/finwire_ev_infrastructure_growth.csv) | [Przyrost ładowarek finwire](https://finwire.pl/mapa-ladowarek) | % | miesiąc | [v1](https://finwire.pl/mapa-ladowarek#przyrost) |
| [`finwire_ev_share_new_cars.csv`](indeksy/finwire_ev_share_new_cars.csv) | [Udział elektryków w nowych autach finwire](https://finwire.pl/samochody-elektryczne) | % | rok | [v1](https://finwire.pl/samochody-elektryczne#metoda) |
| [`finwire_family_allowance_real.csv`](indeksy/finwire_family_allowance_real.csv) | [Realny zasiłek rodzinny finwire](https://finwire.pl/swiadczenia-rodzinne) | zł | miesiąc | [v1](https://finwire.pl/swiadczenia-rodzinne#realna-wartosc) |
| [`finwire_fixed_cost_burden.csv`](indeksy/finwire_fixed_cost_burden.csv) | [Sztywne koszty gospodarstwa finwire](https://finwire.pl/indeksy/sztywne-koszty-gospodarstwa) | % | miesiąc | [v1](https://finwire.pl/indeksy/sztywne-koszty-gospodarstwa#metoda) |
| [`finwire_fixed_rate_premium.csv`](indeksy/finwire_fixed_rate_premium.csv) | [Premia za stałą stopę finwire](https://finwire.pl/indeksy/ryzyko-raty) | pkt proc. | dzień | [v1](https://finwire.pl/indeksy/ryzyko-raty#metoda) |
| [`finwire_forecast_accuracy.csv`](indeksy/finwire_forecast_accuracy.csv) | [Trafność prognoz finwire](https://finwire.pl/prognozy-dla-polski#trafnosc) | pkt proc. | rok | [v1](https://finwire.pl/prognozy-dla-polski#metoda) |
| [`finwire_free_loan_limit.csv`](indeksy/finwire_free_loan_limit.csv) | [Limit darmowej pożyczki finwire](https://finwire.pl/rankingi/pozyczki-pozabankowe) | zł | dzień | [v1](https://finwire.pl/rankingi/pozyczki-pozabankowe#warstwa-rynku) |
| [`finwire_fuelcast_diesel_3m.csv`](indeksy/finwire_fuelcast_diesel_3m.csv) | [Finwire Fuelcast: cena oleju napędowego za 3 miesiące](https://finwire.pl/prognoza-cen-paliw) | zł/l | dzień | [v2](https://finwire.pl/prognoza-cen-paliw#metoda) |
| [`finwire_fuelcast_lpg_3m.csv`](indeksy/finwire_fuelcast_lpg_3m.csv) | [Finwire Fuelcast: cena autogazu LPG za 3 miesiące](https://finwire.pl/prognoza-cen-paliw) | zł/l | dzień | [v2](https://finwire.pl/prognoza-cen-paliw#metoda) |
| [`finwire_fuelcast_pb95_3m.csv`](indeksy/finwire_fuelcast_pb95_3m.csv) | [Finwire Fuelcast: cena benzyny 95 za 3 miesiące](https://finwire.pl/prognoza-cen-paliw) | zł/l | dzień | [v2](https://finwire.pl/prognoza-cen-paliw#metoda) |
| [`finwire_fund_flows_index.csv`](indeksy/finwire_fund_flows_index.csv) | [Indeks napływów do funduszy finwire](https://finwire.pl/fundusze-inwestycyjne) | % | miesiąc | [v1](https://finwire.pl/fundusze-inwestycyjne#metoda) |
| [`finwire_fxcast_chf_3m.csv`](indeksy/finwire_fxcast_chf_3m.csv) | [Finwire FXcast: zasięg kursu franka w 3 miesiące](https://finwire.pl/prognoza-kursu-franka) | % | dzień | [v1](https://finwire.pl/prognoza-kursu-franka#metoda) |
| [`finwire_fxcast_eur_3m.csv`](indeksy/finwire_fxcast_eur_3m.csv) | [Finwire FXcast: zasięg kursu euro w 3 miesiące](https://finwire.pl/prognoza-kursu-euro) | % | dzień | [v1](https://finwire.pl/prognoza-kursu-euro#metoda) |
| [`finwire_fxcast_gbp_3m.csv`](indeksy/finwire_fxcast_gbp_3m.csv) | [Finwire FXcast: zasięg kursu funta w 3 miesiące](https://finwire.pl/prognoza-kursu-funta) | % | dzień | [v1](https://finwire.pl/prognoza-kursu-funta#metoda) |
| [`finwire_fxcast_nok_3m.csv`](indeksy/finwire_fxcast_nok_3m.csv) | [Finwire FXcast: zasięg kursu korony norweskiej w 3 miesiące](https://finwire.pl/prognoza-kursu-korony-norweskiej) | % | dzień | [v1](https://finwire.pl/prognoza-kursu-korony-norweskiej#metoda) |
| [`finwire_fxcast_usd_3m.csv`](indeksy/finwire_fxcast_usd_3m.csv) | [Finwire FXcast: zasięg kursu dolara w 3 miesiące](https://finwire.pl/prognoza-kursu-dolara) | % | dzień | [v1](https://finwire.pl/prognoza-kursu-dolara#metoda) |
| [`finwire_gas_region_spread.csv`](indeksy/finwire_gas_region_spread.csv) | [Rozstrzał cen gazu finwire](https://finwire.pl/ceny-gazu) | zł/kWh | rok | [v1](https://finwire.pl/ceny-gazu#rok-po-roku) |
| [`finwire_gmina_spending_per_capita.csv`](indeksy/finwire_gmina_spending_per_capita.csv) | [Wydatki gmin na mieszkańca finwire](https://finwire.pl/budzet-gminy) | zł na mieszkańca | rok | [v1](https://finwire.pl/budzet-gminy#metoda) |
| [`finwire_gold_avg_change.csv`](indeksy/finwire_gold_avg_change.csv) | [Zmiana średniej ceny złota finwire](https://finwire.pl/zloto) | % | rok | [v1](https://finwire.pl/zloto#rok-po-roku) |
| [`finwire_gold_silver_ratio.csv`](indeksy/finwire_gold_silver_ratio.csv) | [Wskaźnik złoto do srebra finwire](https://finwire.pl/srebro) | uncji srebra za uncję złota | miesiąc | [v1](https://finwire.pl/srebro#metodologia) |
| [`finwire_health_contribution_forecast.csv`](indeksy/finwire_health_contribution_forecast.csv) | [Predykcja składki zdrowotnej finwire](https://finwire.pl/ubezpieczenie-zdrowotne) | zł | kwartał | [v1](https://finwire.pl/ubezpieczenie-zdrowotne#predykcja) |
| [`finwire_heat_price.csv`](indeksy/finwire_heat_price.csv) | [Cena ciepła finwire](https://finwire.pl/indeksy/cena-ciepla) | zł/kWh | dzień | [v1](https://finwire.pl/indeksy/cena-ciepla#metoda) |
| [`finwire_heating_season_cost.csv`](indeksy/finwire_heating_season_cost.csv) | [Koszt sezonu grzewczego finwire](https://finwire.pl/sezon-grzewczy) | zł/sezon | dzień | [v1](https://finwire.pl/sezon-grzewczy#koszt-sezonu) |
| [`finwire_heating_season_index.csv`](indeksy/finwire_heating_season_index.csv) | [Indeks chłodu sezonu finwire](https://finwire.pl/sezon-grzewczy) | indeks | dzień | [v1](https://finwire.pl/sezon-grzewczy#metoda) |
| [`finwire_house_build_cost.csv`](indeksy/finwire_house_build_cost.csv) | [Koszt budowy domu finwire](https://finwire.pl/koszt-budowy-domu) | zł | kwartał | [v1](https://finwire.pl/koszt-budowy-domu#dom-120-m2) |
| [`finwire_household_inflation_index.csv`](indeksy/finwire_household_inflation_index.csv) | [Inflacja gospodarstw domowych finwire](https://finwire.pl/indeksy/inflacja-gospodarstw-domowych) | % | miesiąc | [v1](https://finwire.pl/indeksy/inflacja-gospodarstw-domowych#metoda) |
| [`finwire_household_invested_share.csv`](indeksy/finwire_household_invested_share.csv) | [Udział oszczędności pracujących finwire](https://finwire.pl/oszczednosci-polakow) | % aktywów | kwartał | [v1](https://finwire.pl/oszczednosci-polakow#metoda) |
| [`finwire_housing_affordability_barometer.csv`](indeksy/finwire_housing_affordability_barometer.csv) | [Barometr dostępności mieszkania finwire](https://finwire.pl/barometr-dostepnosci-mieszkania) | m² | miesiąc | [v1](https://finwire.pl/barometr-dostepnosci-mieszkania#metodologia) |
| [`finwire_housing_carry.csv`](indeksy/finwire_housing_carry.csv) | [Carry nieruchomości finwire](https://finwire.pl/indeksy/carry-nieruchomosci) | pkt proc. | miesiąc | [v1](https://finwire.pl/indeksy/carry-nieruchomosci#metoda) |
| [`finwire_housing_permits_index.csv`](indeksy/finwire_housing_permits_index.csv) | [Indeks pozwoleń na budowę finwire](https://finwire.pl/pozwolenia-na-budowe) | decyzji (12 mies.) | miesiąc | [v1](https://finwire.pl/pozwolenia-na-budowe#metoda) |
| [`finwire_housing_pressure.csv`](indeksy/finwire_housing_pressure.csv) | [Presja demograficzna na mieszkania finwire](https://finwire.pl/indeksy/presja-demograficzna) | os. na 1 mieszkanie | rok | [v1](https://finwire.pl/indeksy/presja-demograficzna#metoda) |
| [`finwire_housing_valuation_gap.csv`](indeksy/finwire_housing_valuation_gap.csv) | [Finwire Housecast](https://finwire.pl/prognoza-cen-mieszkan) | % | kwartał | [v1](https://finwire.pl/prognoza-cen-mieszkan#finwire-housecast-metoda) |
| [`finwire_hurtcast_diesel.csv`](indeksy/finwire_hurtcast_diesel.csv) | [Finwire Hurtcast: olej napędowy](https://finwire.pl/hurtowe-ceny-paliw) | zł/l | dzień | [v1](https://finwire.pl/hurtowe-ceny-paliw#metoda) |
| [`finwire_hurtcast_pb95.csv`](indeksy/finwire_hurtcast_pb95.csv) | [Finwire Hurtcast: benzyna 95](https://finwire.pl/hurtowe-ceny-paliw) | zł/l | dzień | [v1](https://finwire.pl/hurtowe-ceny-paliw#metoda) |
| [`finwire_ike_ikze_avg_balance.csv`](indeksy/finwire_ike_ikze_avg_balance.csv) | [Średnie saldo IKE i IKZE finwire](https://finwire.pl/kalkulatory/ike-ikze) | zł | półrocze | [v1](https://finwire.pl/kalkulatory/ike-ikze#rynek-ike-ikze-metoda) |
| [`finwire_knf_warnings_monitor.csv`](indeksy/finwire_knf_warnings_monitor.csv) | [Monitor ostrzeżeń KNF finwire](https://finwire.pl/ostrzezenia-knf) | wpisów | tydzień | [v1](https://finwire.pl/ostrzezenia-knf#metoda) |
| [`finwire_legal_calendar.csv`](indeksy/finwire_legal_calendar.csv) | [Kalendarz zmian w finansach finwire](https://finwire.pl/kalendarz-zmian) | liczba | dzień | [v1](https://finwire.pl/kalendarz-zmian#metodologia) |
| [`finwire_life_avg_premium.csv`](indeksy/finwire_life_avg_premium.csv) | [Średnia składka na polisę na życie finwire](https://finwire.pl/ubezpieczenie-na-zycie) | zł | kwartał | [v1](https://finwire.pl/ubezpieczenie-na-zycie#metoda-skladki) |
| [`finwire_local_tax_squeeze.csv`](indeksy/finwire_local_tax_squeeze.csv) | [Nożyce fiskalne gmin finwire](https://finwire.pl/najbogatsze-gminy#nozyce-fiskalne) | % | rok | [v1](https://finwire.pl/najbogatsze-gminy#nozyce-fiskalne-metoda) |
| [`finwire_location_premium.csv`](indeksy/finwire_location_premium.csv) | [Premia za okolicę finwire](https://finwire.pl/ceny-mieszkan/warszawa#premia-za-okolice) | % | kwartał | [v1](https://finwire.pl/ceny-mieszkan/warszawa#premia-za-okolice-metoda) |
| [`finwire_lpg_share_pb95.csv`](indeksy/finwire_lpg_share_pb95.csv) | [LPG wobec benzyny finwire](https://finwire.pl/ceny-paliw#lpg) | % ceny litra Pb95 | tydzień | [v1](https://finwire.pl/ceny-paliw#lpg) |
| [`finwire_mortgage_barometer.csv`](indeksy/finwire_mortgage_barometer.csv) | [Barometr kredytu hipotecznego finwire](https://finwire.pl/barometr-kredytu-hipotecznego) | % | dzień | [v2](https://finwire.pl/barometr-kredytu-hipotecznego#metoda) |
| [`finwire_mortgage_cost_barometer.csv`](indeksy/finwire_mortgage_cost_barometer.csv) | [Barometr kosztu kredytu finwire](https://finwire.pl/barometr-kosztu-kredytu-hipotecznego) | zł/mies. | miesiąc | [v1](https://finwire.pl/barometr-kosztu-kredytu-hipotecznego#metodologia) |
| [`finwire_new_business_ratio.csv`](indeksy/finwire_new_business_ratio.csv) | [Wskaźnik nowych firm finwire](https://finwire.pl/finanse-firmy) | na 100 zamknięć | miesiąc | [v1](https://finwire.pl/finanse-firmy#nowe-firmy) |
| [`finwire_new_companies_pulse.csv`](indeksy/finwire_new_companies_pulse.csv) | [Puls nowych firm finwire](https://finwire.pl/finanse-firmy) | % r/r | miesiąc | [v1](https://finwire.pl/finanse-firmy#nowe-spolki) |
| [`finwire_next_year_limits.csv`](indeksy/finwire_next_year_limits.csv) | [Limity na przyszły rok finwire](https://finwire.pl/indeksy/limity-na-przyszly-rok) | % | dzień | [v1](https://finwire.pl/indeksy/limity-na-przyszly-rok#metoda) |
| [`finwire_nowcast.csv`](indeksy/finwire_nowcast.csv) | [Finwire Nowcast](https://finwire.pl/nowcast) | % | miesiąc | [v1](https://finwire.pl/nowcast#metodologia) |
| [`finwire_npl_forecast.csv`](indeksy/finwire_npl_forecast.csv) | [Stres kredytowy wyprzedzający finwire](https://finwire.pl/mapa-stresu-kredytowego#kredyty-zagrozone) | % | miesiąc | [v1](https://finwire.pl/mapa-stresu-kredytowego#kredyty-zagrozone-metoda) |
| [`finwire_oc_avg_premium.csv`](indeksy/finwire_oc_avg_premium.csv) | [Średnia składka OC finwire](https://finwire.pl/ubezpieczenia/srednia-cena-oc) | zł | kwartał | [v1](https://finwire.pl/ubezpieczenia/srednia-cena-oc#metoda) |
| [`finwire_oecd_pension_gap.csv`](indeksy/finwire_oecd_pension_gap.csv) | [Emerytura w Polsce wobec OECD finwire](https://finwire.pl/prognoza-emerytury) | pkt proc. | rok | [v1](https://finwire.pl/prognoza-emerytury#na-tle-oecd) |
| [`finwire_oecd_tax_wedge_gap.csv`](indeksy/finwire_oecd_tax_wedge_gap.csv) | [Klin podatkowy w Polsce wobec OECD finwire](https://finwire.pl/zarobki/europa) | pkt proc. | rok | [v1](https://finwire.pl/zarobki/europa#klin-oecd) |
| [`finwire_ofe_vs_subaccount_10y.csv`](indeksy/finwire_ofe_vs_subaccount_10y.csv) | [Różnica OFE i subkonta ZUS finwire](https://finwire.pl/ofe) | pp | półrocze | [v1](https://finwire.pl/ofe#ofe-metoda) |
| [`finwire_offer_ticker.csv`](indeksy/finwire_offer_ticker.csv) | [Ticker zmian ofert finwire](https://finwire.pl/zmiany-ofert) | liczba | dzień | [v1](https://finwire.pl/zmiany-ofert#metoda) |
| [`finwire_pension_forecast.csv`](indeksy/finwire_pension_forecast.csv) | [Prognoza emerytur finwire](https://finwire.pl/prognoza-emerytury) | % | rok | [v1](https://finwire.pl/prognoza-emerytury#metodologia) |
| [`finwire_pension_wage_ratio.csv`](indeksy/finwire_pension_wage_ratio.csv) | [Emerytura do płacy finwire](https://finwire.pl/przecietna-emerytura) | % | miesiąc | [v1](https://finwire.pl/przecietna-emerytura#metoda) |
| [`finwire_pit_per_capita.csv`](indeksy/finwire_pit_per_capita.csv) | [PIT na mieszkańca finwire](https://finwire.pl/najbogatsze-gminy#podatek-pit) | zł | rok | [v1](https://finwire.pl/najbogatsze-gminy#podatek-pit-metoda) |
| [`finwire_pit_top_bracket_multiplier.csv`](indeksy/finwire_pit_top_bracket_multiplier.csv) | [Mnożnik drugiego progu PIT finwire](https://finwire.pl/rozliczenie-pit#pit-w-liczbach) | razy | rok | [v1](https://finwire.pl/rozliczenie-pit#pit-w-liczbach-metoda) |
| [`finwire_pl_de_yield_spread.csv`](indeksy/finwire_pl_de_yield_spread.csv) | [Różnica kosztu długu Polska-Niemcy finwire](https://finwire.pl/rentownosci-obligacji#roznica-polska-niemcy) | pkt proc. | miesiąc | [v1](https://finwire.pl/rentownosci-obligacji#roznica-polska-niemcy-metoda) |
| [`finwire_poland_rating.csv`](indeksy/finwire_poland_rating.csv) | [Rating Polski finwire](https://finwire.pl/dlug-publiczny) | stopnia | rok | [v1](https://finwire.pl/dlug-publiczny#rating) |
| [`finwire_policy_rate_rank.csv`](indeksy/finwire_policy_rate_rank.csv) | [Pozycja stopy NBP finwire](https://finwire.pl/stopy-procentowe) | miejsce | miesiąc | [v1](https://finwire.pl/stopy-procentowe#stopa-nbp-na-tle-swiata) |
| [`finwire_power_price_index.csv`](indeksy/finwire_power_price_index.csv) | [Indeks ceny prądu finwire](https://finwire.pl/ceny-pradu-jutro) | zł/MWh | dzień | [v1](https://finwire.pl/ceny-pradu-jutro#metoda) |
| [`finwire_ppk_avg_account.csv`](indeksy/finwire_ppk_avg_account.csv) | [Średnie konto PPK finwire](https://finwire.pl/kalkulatory/ppk) | zł | miesiąc | [v1](https://finwire.pl/kalkulatory/ppk#ppk-w-liczbach) |
| [`finwire_price_gap_index.csv`](indeksy/finwire_price_gap_index.csv) | [Indeks luki cenowej finwire](https://finwire.pl/indeksy/luka-cenowa) | % | kwartał | [v1](https://finwire.pl/indeksy/luka-cenowa#metoda) |
| [`finwire_property_tax_cap.csv`](indeksy/finwire_property_tax_cap.csv) | [Granica podatku od mieszkań finwire](https://finwire.pl/kalkulatory/podatek-od-nieruchomosci#przyszly-rok) | zł/m² | rok | [v1](https://finwire.pl/kalkulatory/podatek-od-nieruchomosci#przyszly-rok-metoda) |
| [`finwire_prosumer_gap.csv`](indeksy/finwire_prosumer_gap.csv) | [Luka prosumenta finwire](https://finwire.pl/rcem) | % ceny 1 kWh z sieci | miesiąc | [v1](https://finwire.pl/rcem#metoda) |
| [`finwire_public_debt_per_capita.csv`](indeksy/finwire_public_debt_per_capita.csv) | [Dług na osobę finwire](https://finwire.pl/dlug-publiczny) | zł | miesiąc | [v1](https://finwire.pl/dlug-publiczny#metoda) |
| [`finwire_purchasing_power_barometer.csv`](indeksy/finwire_purchasing_power_barometer.csv) | [Barometr siły nabywczej złotówki finwire](https://finwire.pl/barometr-sily-nabywczej-zlotowki) | zł | miesiąc | [v2](https://finwire.pl/barometr-sily-nabywczej-zlotowki#metodologia) |
| [`finwire_quarters_without_recession.csv`](indeksy/finwire_quarters_without_recession.csv) | [Licznik kwartałów bez recesji finwire](https://finwire.pl/pkb) | kwartałów | kwartał | [v1](https://finwire.pl/pkb#metoda) |
| [`finwire_rate_risk_gauge.csv`](indeksy/finwire_rate_risk_gauge.csv) | [Ryzyko raty finwire](https://finwire.pl/indeksy/ryzyko-raty) | % | dzień | [v1](https://finwire.pl/indeksy/ryzyko-raty#metoda) |
| [`finwire_rcn_price_index.csv`](indeksy/finwire_rcn_price_index.csv) | [Indeks cen transakcyjnych finwire](https://finwire.pl/raporty/indeks-cen-transakcyjnych) | zł/m² | kwartał | [v1](https://finwire.pl/raporty/indeks-cen-transakcyjnych#metodologia) |
| [`finwire_real_avg_deposit_rate.csv`](indeksy/finwire_real_avg_deposit_rate.csv) | [Realne oprocentowanie przeciętnej lokaty finwire](https://finwire.pl/indeksy/lokaty) | pkt proc. | rok | [v1](https://finwire.pl/indeksy/lokaty#srednie-oprocentowanie-lokat-metoda) |
| [`finwire_real_deposit_rate_barometer.csv`](indeksy/finwire_real_deposit_rate_barometer.csv) | [Barometr opłacalności lokat finwire](https://finwire.pl/barometr-oplacalnosci-lokat) | pp | miesiąc | [v2](https://finwire.pl/barometr-oplacalnosci-lokat#metodologia) |
| [`finwire_resort_fee_family_week.csv`](indeksy/finwire_resort_fee_family_week.csv) | [Tydzień rodziny w opłacie miejscowej finwire](https://finwire.pl/oplaty-lokalne#oplata-miejscowa) | zł | rok | [v1](https://finwire.pl/oplaty-lokalne#metoda) |
| [`finwire_retail_bond_premium.csv`](indeksy/finwire_retail_bond_premium.csv) | [Premia obligacji skarbowych finwire](https://finwire.pl/indeksy/premia-obligacji-skarbowych) | pkt proc. | miesiąc | [v1](https://finwire.pl/indeksy/premia-obligacji-skarbowych#metoda) |
| [`finwire_rkm_offer_fit.csv`](indeksy/finwire_rkm_offer_fit.csv) | [Mieszkania w limicie kredytu bez wkładu finwire](https://finwire.pl/kredyt-bez-wkladu-wlasnego) | % | dzień | [v1](https://finwire.pl/kredyt-bez-wkladu-wlasnego#limity-cen-m2) |
| [`finwire_savings_bond_sales.csv`](indeksy/finwire_savings_bond_sales.csv) | [Licznik obligacji oszczędnościowych finwire](https://finwire.pl/obligacje-skarbowe) | mld zł | miesiąc | [v1](https://finwire.pl/obligacje-skarbowe#sprzedaz-obligacji) |
| [`finwire_savings_rate_index.csv`](indeksy/finwire_savings_rate_index.csv) | [Indeks kont oszczędnościowych finwire](https://finwire.pl/indeksy/konta-oszczednosciowe) | % | miesiąc | [v1](https://finwire.pl/indeksy/konta-oszczednosciowe#metoda) |
| [`finwire_shopping_basket_index.csv`](indeksy/finwire_shopping_basket_index.csv) | [Koszyk zakupowy finwire](https://finwire.pl/ceny-w-sklepach) | zł | miesiąc | [v1](https://finwire.pl/ceny-w-sklepach#metoda) |
| [`finwire_suburban_discount.csv`](indeksy/finwire_suburban_discount.csv) | [Rabat podmiejski finwire](https://finwire.pl/najtansze-mieszkania-w-polsce#rabat-podmiejski) | % | kwartał | [v1](https://finwire.pl/najtansze-mieszkania-w-polsce#rabat-podmiejski-metoda) |
| [`finwire_tax_rulings_pulse.csv`](indeksy/finwire_tax_rulings_pulse.csv) | [Puls interpretacji podatkowych finwire](https://finwire.pl/rozliczenie-pit) | interpretacji | tydzień | [v1](https://finwire.pl/rozliczenie-pit#interpretacje-metoda) |
| [`finwire_teacher_median_ratio.csv`](indeksy/finwire_teacher_median_ratio.csv) | [Pensja nauczyciela na tle mediany finwire](https://finwire.pl/kalkulatory/zarobki-nauczyciel) | % mediany | miesiąc | [v1](https://finwire.pl/kalkulatory/zarobki-nauczyciel#na-tle-mediany) |
| [`finwire_tourism_pressure.csv`](indeksy/finwire_tourism_pressure.csv) | [Presja turystyczna finwire](https://finwire.pl/najem-krotkoterminowy) | na 1000 mieszkańców | rok | [v1](https://finwire.pl/najem-krotkoterminowy#presja-turystyczna) |
| [`finwire_us_debt_per_second.csv`](indeksy/finwire_us_debt_per_second.csv) | [Licznik długu USA finwire](https://finwire.pl/gospodarka-usa) | USD/s | dzień | [v1](https://finwire.pl/gospodarka-usa#licznik-dlugu-usa) |
| [`finwire_us_real_wage_growth.csv`](indeksy/finwire_us_real_wage_growth.csv) | [Realne płace w USA finwire](https://finwire.pl/gospodarka-usa) | pkt proc. | miesiąc | [v1](https://finwire.pl/gospodarka-usa#realne-place-w-usa) |
| [`finwire_waste_fee_pl.csv`](indeksy/finwire_waste_fee_pl.csv) | [Opłata za odpady finwire](https://finwire.pl/kalkulatory/oplata-za-smieci) | zł/os./mies. | rok | [v1](https://finwire.pl/kalkulatory/oplata-za-smieci) |

## `szacunki/limity-na-przyszly-rok.csv`

Jeden wiersz na pozycję i rok docelowy. Wiersze lat ubiegłych zostają w pliku z ostatnim stanem.

| Kolumna | Typ | Opis |
|---|---|---|
| `key` | tekst | klucz pozycji (tabela pozycji niżej) |
| `name_pl` | tekst | nazwa pozycji |
| `target_year` | liczba całkowita | rok, w którym obowiązuje wartość |
| `unit` | tekst | `pln` (zł) albo `index` (wskaźnik w %, 100 = bez zmiany) |
| `stage` | tekst | etap (tabela etapów niżej) |
| `value` | liczba | wartość pokazywana: liczba z aktu, gdy jest, inaczej szacunek |
| `low` | liczba | dolna granica przedziału 80% szacunku; przy liczbie z aktu równa wartości |
| `high` | liczba | górna granica przedziału 80% szacunku |
| `projection` | liczba | szacunek z wzoru ustawowego, także po ogłoszeniu aktu |
| `official_value` | liczba | liczba z aktu albo komunikatu |
| `official_source` | tekst | akt albo komunikat, z którego jest liczba |
| `official_url` | URL | tekst aktu |
| `effective_from` | data | dzień, od którego wartość obowiązuje |
| `estimate_before_official` | liczba | nasz szacunek z dnia przed ogłoszeniem aktu |
| `estimate_before_official_as_of` | data | dzień tego szacunku |
| `as_of` | data | dzień danych, na których policzono wiersz |
| `legal_basis` | tekst | podstawa prawna wzoru |
| `legal_basis_url` | URL | tekst ustawy |
| `page_url` | URL | strona finwire.pl z tą pozycją |

### Etapy

| `stage` | Znaczenie |
|---|---|
| `projekcja` | szacunek z wzoru ustawowego na danych dostępnych w dniu `as_of` |
| `projekt` | liczba z projektu rządu |
| `obwieszczenie` | liczba ogłoszona (dla limitów w euro: znany kurs NBP), przed dniem wejścia w życie |
| `obowiazuje` | liczba obowiązuje od `effective_from` |

### Pozycje

| `key` | Pozycja | Jednostka | Podstawa prawna |
|---|---|---|---|
| `pension_indexation` | [Wskaźnik waloryzacji emerytur i rent](https://finwire.pl/waloryzacja-emerytur) | wskaźnik w % (100 = bez zmiany) | [art. 89 ust. 1-2, ustawa o emeryturach i rentach z FUS (Dz.U. 2026 poz. 1533)](https://api.sejm.gov.pl/eli/acts/DU/2026/1533/text.pdf) |
| `min_pension` | [Najniższa emerytura](https://finwire.pl/waloryzacja-emerytur) | zł | [art. 88 ust. 2 i art. 94 ust. 2, ustawa o emeryturach i rentach z FUS (Dz.U. 2026 poz. 1533)](https://api.sejm.gov.pl/eli/acts/DU/2026/1533/text.pdf) |
| `min_wage` | [Płaca minimalna](https://finwire.pl/placa-minimalna) | zł | [art. 5 ust. 1 i 4, ustawa o minimalnym wynagrodzeniu za pracę (Dz.U. 2024 poz. 1773)](https://api.sejm.gov.pl/eli/acts/DU/2024/1773/text.pdf) |
| `min_hourly` | [Minimalna stawka godzinowa](https://finwire.pl/placa-minimalna) | zł | [art. 2 ust. 3a i art. 5a, ustawa o minimalnym wynagrodzeniu za pracę (Dz.U. 2024 poz. 1773)](https://api.sejm.gov.pl/eli/acts/DU/2024/1773/text.pdf) |
| `zus_preferential_base` | [Podstawa preferencyjnego ZUS](https://finwire.pl/kalkulatory/skladki-zus) | zł | [art. 18a ust. 1, ustawa o systemie ubezpieczeń społecznych (Dz.U. 2026 poz. 1474)](https://api.sejm.gov.pl/eli/acts/DU/2026/1474/text.pdf) |
| `prognosed_wage` | [Prognozowane przeciętne wynagrodzenie](https://finwire.pl/stawki-i-limity) | zł | [art. 19 ust. 1 i 10, ustawa o systemie ubezpieczeń społecznych (Dz.U. 2026 poz. 1474)](https://api.sejm.gov.pl/eli/acts/DU/2026/1474/text.pdf) |
| `ike` | [Limit wpłat na IKE](https://finwire.pl/kalkulatory/ike-ikze) | zł | [art. 13 ust. 1 i 1a, ustawa o IKE i IKZE (Dz.U. 2026 poz. 91)](https://api.sejm.gov.pl/eli/acts/DU/2026/91/text.pdf) |
| `ikze` | [Limit wpłat na IKZE](https://finwire.pl/kalkulatory/ike-ikze) | zł | [art. 13a ust. 1 i 2, ustawa o IKE i IKZE (Dz.U. 2026 poz. 91)](https://api.sejm.gov.pl/eli/acts/DU/2026/91/text.pdf) |
| `ikze_self_employed` | [Limit IKZE dla prowadzących firmę](https://finwire.pl/kalkulatory/ike-ikze) | zł | [art. 13a ust. 1a i 2, ustawa o IKE i IKZE (Dz.U. 2026 poz. 91)](https://api.sejm.gov.pl/eli/acts/DU/2026/91/text.pdf) |
| `pension_base_cap_30x` | [Limit 30-krotności składek ZUS](https://finwire.pl/kalkulatory/skladki-zus) | zł | [art. 19 ust. 1, ustawa o systemie ubezpieczeń społecznych (Dz.U. 2026 poz. 1474)](https://api.sejm.gov.pl/eli/acts/DU/2026/1474/text.pdf) |
| `zus_full_base` | [Podstawa pełnego ZUS przedsiębiorcy](https://finwire.pl/kalkulatory/skladki-zus) | zł | [art. 18 ust. 8, ustawa o systemie ubezpieczeń społecznych (Dz.U. 2026 poz. 1474)](https://api.sejm.gov.pl/eli/acts/DU/2026/1474/text.pdf) |
| `ryczalt_limit` | [Limit przychodów na ryczałcie](https://finwire.pl/kalkulatory/ryczalt-ewidencjonowany) | zł | [art. 6 ust. 4 pkt 1 i art. 4 ust. 2, ustawa o zryczałtowanym podatku dochodowym (Dz.U. 2025 poz. 843)](https://api.sejm.gov.pl/eli/acts/DU/2025/843/text.pdf) |
| `cit_small_taxpayer` | [Limit małego podatnika CIT](https://finwire.pl/kalkulatory/jdg-czy-spolka) | zł | [art. 4a pkt 10, ustawa o CIT (Dz.U. 2026 poz. 554)](https://api.sejm.gov.pl/eli/acts/DU/2026/554/text.pdf) |
| `vat_small_taxpayer` | [Limit małego podatnika VAT](https://finwire.pl/stawki-i-limity) | zł | [art. 2 pkt 25, ustawa o VAT (Dz.U. 2026 poz. 1263)](https://api.sejm.gov.pl/eli/acts/DU/2026/1263/text.pdf) |
| `pit_small_taxpayer` | [Limit małego podatnika PIT](https://finwire.pl/kalkulatory/forma-opodatkowania) | zł | [art. 5a pkt 20, ustawa o PIT (Dz.U. 2026 poz. 592)](https://api.sejm.gov.pl/eli/acts/DU/2026/592/text.pdf) |
| `depreciation_de_minimis` | [Limit jednorazowej amortyzacji de minimis](https://finwire.pl/stawki-i-limity) | zł | [art. 22k ust. 7 i 10, ustawa o PIT (Dz.U. 2026 poz. 592)](https://api.sejm.gov.pl/eli/acts/DU/2026/592/text.pdf) |
| `full_accounting_threshold` | [Próg pełnej księgowości](https://finwire.pl/kalkulatory/forma-opodatkowania) | zł | [art. 2 ust. 1 pkt 2 i ust. 3, ustawa o rachunkowości (Dz.U. 2026 poz. 522)](https://api.sejm.gov.pl/eli/acts/DU/2026/522/text.pdf) |
| `kks_offence_threshold` | [Próg wykroczenia skarbowego](https://finwire.pl/stawki-i-limity) | zł | [art. 53 § 3, Kodeks karny skarbowy (Dz.U. 2025 poz. 633)](https://api.sejm.gov.pl/eli/acts/DU/2025/633/text.pdf) |

## `szacunki/limity-na-przyszly-rok-sciezka.csv`

Szacunek każdej pozycji w kolejnych dniach, rosnąco po `as_of`.

| Kolumna | Typ | Opis |
|---|---|---|
| `key` | tekst | klucz pozycji |
| `target_year` | liczba całkowita | rok docelowy |
| `as_of` | data | dzień danych szacunku |
| `value` | liczba | szacunek albo liczba z aktu w tym dniu |
| `low`, `high` | liczba | przedział 80% (puste po ogłoszeniu aktu) |
| `stage` | tekst | etap w tym dniu |

## `szacunki/limity-na-przyszly-rok-trafnosc.csv`

Szacunki z danych dostępnych w danym dniu lat ubiegłych wobec liczby z aktu.

| Kolumna | Typ | Opis |
|---|---|---|
| `key` | tekst | klucz pozycji |
| `target_year` | liczba całkowita | rok docelowy |
| `horizon` | tekst | moment szacunku (np. `czerwiec`, `wrzesień`, `grudzień` roku poprzedniego, `pełne dane`) |
| `as_of` | data | dzień danych szacunku |
| `projected` | liczba | szacunek |
| `low`, `high` | liczba | przedział 80% szacunku |
| `actual` | liczba | liczba z aktu |

## English

Column names are in English. `period_type`: day, week, month, quarter, halfyear, year. Units: `percent` %, `pp` percentage points, `pln` PLN, `pln_m2` PLN per m², `m2` m², `index` unitless, `points` index points, `count` count. Stages of estimates: `projekcja` formula estimate, `projekt` government draft, `obwieszczenie` announced, `obowiazuje` in force.
