# Data dictionary

Columns, units and periods of the files in this repository. Numbers use a decimal point and no thousands separator; an empty cell means no value. Columns ending in `_pl` hold Polish text, columns ending in `_en` the English version.

## `indices.csv`

Catalog: one row per index with history in the repository.

| Column | Type | Description |
|---|---|---|
| `id` | text | `finwire_*` identifier, also the history file name and the id in the API |
| `name_pl` | text | index name in Polish, as on finwire.pl |
| `name_en` | text | index name in English |
| `short_name_pl` | text | short name in Polish, for tables |
| `group` | text | topic group: `credit`, `savings`, `housing`, `market`, `law`, `health` |
| `kind` | text | `index` (reading from data) or `forecast` (forecast or model estimate) |
| `unit` | text | unit code (see Units) |
| `unit_label_pl` | text | unit as displayed on finwire.pl, in Polish, when more specific than `unit` |
| `unit_label_en` | text | the same unit label in English |
| `precision` | integer | decimal places shown on finwire.pl |
| `period_type` | text | period type (see Period types) |
| `method_version` | integer | current method version |
| `first_period` | text | first period in the history file |
| `last_period` | text | last period in the history file |
| `points` | integer | number of rows in the history file |
| `file` | text | path of the history file |
| `page_url` | URL | index page on finwire.pl (in Polish): latest reading, chart, methodology, sources |
| `methodology_url` | URL | methodology section |
| `description_pl` | text | index description in Polish |
| `description_en` | text | index description in English |
| `sources` | text | input data sources, as named by the publisher (mostly in Polish), separated by ` \| ` |
| `source_urls` | text | source URLs in the same order, separated by ` \| ` (empty when a source has no URL) |

## `indices/<id>.csv`

History of one index, ascending by period.

| Column | Type | Description |
|---|---|---|
| `period` | text | reading period, in the format of the index period type |
| `value` | number | index value in the index unit |
| `method_version` | integer | method version used to compute the value |

### Period types

| `period_type` | Period | `period` format |
|---|---|---|
| `day` | day | `YYYY-MM-DD` |
| `week` | week | `YYYY-MM-DD` (day of the weekly reading) |
| `month` | month | `YYYY-MM` |
| `quarter` | quarter | `YYYY-Qn` |
| `halfyear` | half-year | `YYYY-S1`, `YYYY-S2` or the reading month `YYYY-MM` |
| `year` | year | `YYYY` |

### Units

| `unit` | Symbol | Meaning |
|---|---|---|
| `percent` | % | percent |
| `pp` | pp | percentage points |
| `pln` | PLN | Polish zloty |
| `pln_m2` | PLN/m² | Polish zloty per square metre |
| `m2` | m² | square metres |
| `index` | index | unitless number (index, ratio) |
| `points` | pts | index scale points |
| `count` | count | count (items, events, years) |

### Index files

| File | Index | Unit | Period | Method |
|---|---|---|---|---|
| [`finwire_account_cost_index.csv`](indices/finwire_account_cost_index.csv) | [finwire Current Account Cost](https://finwire.pl/rankingi/konta-osobiste) | PLN | month | [v1](https://finwire.pl/rankingi/konta-osobiste#koszt-konta) |
| [`finwire_agri_profitability.csv`](indices/finwire_agri_profitability.csv) | [finwire Farm Profitability Index](https://finwire.pl/oplacalnosc-rolnictwa) | pts (100 = 10-year average) | month | [v1](https://finwire.pl/oplacalnosc-rolnictwa#metodologia) |
| [`finwire_average_pole.csv`](indices/finwire_average_pole.csv) | [finwire Average Pole](https://finwire.pl/przecietny-polak) | % of net pay | month | [v1](https://finwire.pl/przecietny-polak#metoda) |
| [`finwire_bailiff_sale_to_deeds.csv`](indices/finwire_bailiff_sale_to_deeds.csv) | [finwire Bailiff Flat Auction Index](https://finwire.pl/okazje-nieruchomosci/licytacje) | % | month | [v1](https://finwire.pl/okazje-nieruchomosci/licytacje#metoda) |
| [`finwire_bank_interest_share.csv`](indices/finwire_bank_interest_share.csv) | [finwire Interest Share of Bank Income](https://finwire.pl/bank) | % | month | [v1](https://finwire.pl/bank#ile-zarabiaja-banki) |
| [`finwire_bank_penalty_count.csv`](indices/finwire_bank_penalty_count.csv) | [finwire Penalty Counter](https://finwire.pl/indeksy) | penalties | month | [v1](https://finwire.pl/bank) |
| [`finwire_bfg_guarantee_monitor.csv`](indices/finwire_bfg_guarantee_monitor.csv) | [finwire BFG Guarantee Counter](https://finwire.pl/indeksy) | institutions | day | [v1](https://finwire.pl/rankingi/lokaty#gwarancja-bfg) |
| [`finwire_bond_next_rate.csv`](indices/finwire_bond_next_rate.csv) | [Finwire Bondcast - savings bond rate in the next period](https://finwire.pl/obligacje-skarbowe/oprocentowanie-w-kolejnym-okresie) | % | month | [v1](https://finwire.pl/obligacje-skarbowe/oprocentowanie-w-kolejnym-okresie#metoda) |
| [`finwire_borrower_win_share.csv`](indices/finwire_borrower_win_share.csv) | [finwire Rulings for Borrowers](https://finwire.pl/wyroki-kredytowe) | % | month | [v1](https://finwire.pl/wyroki-kredytowe#metoda) |
| [`finwire_borrowing_power_barometer.csv`](indices/finwire_borrowing_power_barometer.csv) | [finwire Borrowing Power Barometer](https://finwire.pl/barometr-zdolnosci-kredytowej) | PLN | month | [v1](https://finwire.pl/barometr-zdolnosci-kredytowej#metodologia) |
| [`finwire_brent_pln.csv`](indices/finwire_brent_pln.csv) | [finwire Brent Oil in PLN](https://finwire.pl/cena-ropy) | PLN per barrel | day | [v1](https://finwire.pl/cena-ropy#metoda) |
| [`finwire_business_account_cost.csv`](indices/finwire_business_account_cost.csv) | [finwire Business Account Cost Without Conditions](https://finwire.pl/rankingi/konta-firmowe) | PLN/month | day | [v1](https://finwire.pl/rankingi/konta-firmowe#warstwa-rynku) |
| [`finwire_business_loan_fee.csv`](indices/finwire_business_loan_fee.csv) | [finwire Business Loan Fee](https://finwire.pl/rankingi/pozyczki-firmowe) | PLN | day | [v1](https://finwire.pl/rankingi/pozyczki-firmowe#warstwa-rynku) |
| [`finwire_car_cost_100km.csv`](indices/finwire_car_cost_100km.csv) | [finwire Cost of 100 km](https://finwire.pl/koszt-auta) | PLN/100 km | day | [v1](https://finwire.pl/koszt-auta#metoda) |
| [`finwire_car_registrations_pulse.csv`](indices/finwire_car_registrations_pulse.csv) | [finwire Car Registrations Pulse](https://finwire.pl/rejestracje-samochodow) | % | month | [v1](https://finwire.pl/rejestracje-samochodow#metoda) |
| [`finwire_care_access_index.csv`](indices/finwire_care_access_index.csv) | [finwire Access to Care Index](https://finwire.pl/kolejki-do-lekarzy) | days | month | [v1](https://finwire.pl/kolejki-do-lekarzy#metoda) |
| [`finwire_care_benefit_real.csv`](indices/finwire_care_benefit_real.csv) | [finwire Real Care Benefit](https://finwire.pl/zasilek-pielegnacyjny) | PLN | month | [v1](https://finwire.pl/zasilek-pielegnacyjny#realna-wartosc) |
| [`finwire_child_benefits_payout.csv`](indices/finwire_child_benefits_payout.csv) | [finwire ZUS Child Benefit Payouts](https://finwire.pl/800-plus) | PLN bn | month | [v1](https://finwire.pl/800-plus#w-liczbach) |
| [`finwire_chinese_brands_share.csv`](indices/finwire_chinese_brands_share.csv) | [finwire Chinese Brands Share](https://finwire.pl/rejestracje-samochodow) | % | month | [v1](https://finwire.pl/rejestracje-samochodow#marki) |
| [`finwire_cigarette_excise_share.csv`](indices/finwire_cigarette_excise_share.csv) | [finwire Excise Share in Cigarette Prices](https://finwire.pl/ceny-w-sklepach) | % | year | [v1](https://finwire.pl/ceny-w-sklepach#akcyza) |
| [`finwire_city_cost_of_living.csv`](indices/finwire_city_cost_of_living.csv) | [finwire City Cost of Living](https://finwire.pl/koszty-zycia) | PLN per month | month | [v1](https://finwire.pl/koszty-zycia#metoda) |
| [`finwire_clean_air_payout_rate.csv`](indices/finwire_clean_air_payout_rate.csv) | [finwire Clean Air Payout Rate](https://finwire.pl/czyste-powietrze) | % | week | [v1](https://finwire.pl/czyste-powietrze#metoda) |
| [`finwire_coal_price_pl.csv`](indices/finwire_coal_price_pl.csv) | [finwire Coal Price](https://finwire.pl/cena-wegla) | PLN/t | year | [v1](https://finwire.pl/cena-wegla#jak-liczymy) |
| [`finwire_consumer_bankruptcies.csv`](indices/finwire_consumer_bankruptcies.csv) | [finwire Consumer Bankruptcy Counter](https://finwire.pl/upadlosc-konsumencka) | bankruptcies | month | [v1](https://finwire.pl/upadlosc-konsumencka#ile-upadlosci) |
| [`finwire_credit_capacity_index.csv`](indices/finwire_credit_capacity_index.csv) | [finwire Credit Capacity Index](https://finwire.pl/indeksy/zdolnosc-kredytowa) | PLN | month | [v1](https://finwire.pl/indeksy/zdolnosc-kredytowa#metoda) |
| [`finwire_credit_card_rate.csv`](indices/finwire_credit_card_rate.csv) | [finwire Credit Card Interest Rate](https://finwire.pl/rankingi/karty-kredytowe) | % | day | [v1](https://finwire.pl/rankingi/karty-kredytowe#warstwa-rynku) |
| [`finwire_credit_market_index.csv`](indices/finwire_credit_market_index.csv) | [finwire Mortgage Market Indicator](https://finwire.pl/wskaznik-rynku-kredytow) | pts | month | [v2](https://finwire.pl/wskaznik-rynku-kredytow#metodologia) |
| [`finwire_credit_stress_index.csv`](indices/finwire_credit_stress_index.csv) | [finwire Credit Stress Map](https://finwire.pl/mapa-stresu-kredytowego) | % | day | [v1](https://finwire.pl/mapa-stresu-kredytowego#metodologia) |
| [`finwire_crude_share_pb95.csv`](indices/finwire_crude_share_pb95.csv) | [finwire Crude Oil in the Petrol Price](https://finwire.pl/cena-ropy) | % of the price per litre | week | [v1](https://finwire.pl/cena-ropy#metoda) |
| [`finwire_daily_price_index.csv`](indices/finwire_daily_price_index.csv) | [finwire Daily Price Index](https://finwire.pl/dzienny-indeks-cen) | index | day | [v1](https://finwire.pl/dzienny-indeks-cen#metoda) |
| [`finwire_deposit_choice_premium.csv`](indices/finwire_deposit_choice_premium.csv) | [finwire Deposit Choice Premium](https://finwire.pl/indeksy/lokaty) | pp | month | [v1](https://finwire.pl/indeksy/lokaty#premia-za-wybor-lokaty) |
| [`finwire_deposit_rate_forecast.csv`](indices/finwire_deposit_rate_forecast.csv) | [Finwire Depocast - new deposit rate forecast](https://finwire.pl/indeksy/prognoza-oprocentowania-lokat) | % | month | [v1](https://finwire.pl/indeksy/prognoza-oprocentowania-lokat#metoda) |
| [`finwire_deposit_rate_index.csv`](indices/finwire_deposit_rate_index.csv) | [finwire Deposit Index](https://finwire.pl/indeksy/lokaty) | % | month | [v1](https://finwire.pl/indeksy/lokaty#metoda) |
| [`finwire_dev_parking_price.csv`](indices/finwire_dev_parking_price.csv) | [finwire Parking Space Price Index](https://finwire.pl/ceny-miejsc-postojowych) | PLN | week | [v1](https://finwire.pl/ceny-miejsc-postojowych#metoda) |
| [`finwire_entry_threshold_index.csv`](indices/finwire_entry_threshold_index.csv) | [finwire Entry Threshold](https://finwire.pl/prog-wejscia) | % | day | [v2](https://finwire.pl/prog-wejscia#metodologia) |
| [`finwire_eu_convergence_years.csv`](indices/finwire_eu_convergence_years.csv) | [finwire EU Catch-Up Counter](https://finwire.pl/pkb-per-capita) | years | year | [v1](https://finwire.pl/pkb-per-capita#metoda) |
| [`finwire_eu_debt_threshold_gap.csv`](indices/finwire_eu_debt_threshold_gap.csv) | [finwire Poland Debt vs 60% of GDP](https://finwire.pl/dlug-publiczny/europa) | pp | quarter | [v1](https://finwire.pl/dlug-publiczny/europa#metoda) |
| [`finwire_eu_fuel_price_gap.csv`](indices/finwire_eu_fuel_price_gap.csv) | [finwire Poland-EU Fuel Price Gap](https://finwire.pl/ceny-paliw-w-europie) | % of EU average | week | [v1](https://finwire.pl/ceny-paliw-w-europie#metoda) |
| [`finwire_eu_household_income_gap.csv`](indices/finwire_eu_household_income_gap.csv) | [finwire Polish Household Income vs EU](https://finwire.pl/zarobki/europa) | % of EU | year | [v1](https://finwire.pl/zarobki/europa#dochod-gospodarstwa) |
| [`finwire_eu_inflation_gap.csv`](indices/finwire_eu_inflation_gap.csv) | [finwire Poland-EU Inflation Gap](https://finwire.pl/inflacja-w-europie) | pp | month | [v1](https://finwire.pl/inflacja-w-europie#metoda) |
| [`finwire_eu_mortgaged_owners.csv`](indices/finwire_eu_mortgaged_owners.csv) | [finwire Homeowners with a Mortgage](https://finwire.pl/ceny-mieszkan/europa) | % of owners | year | [v1](https://finwire.pl/ceny-mieszkan/europa#wlasne-mieszkanie) |
| [`finwire_eu_net_wage_gap.csv`](indices/finwire_eu_net_wage_gap.csv) | [finwire Polish Wage vs EU Average](https://finwire.pl/zarobki/europa) | % of EU average | year | [v1](https://finwire.pl/zarobki/europa#metoda) |
| [`finwire_eu_power_price_gap.csv`](indices/finwire_eu_power_price_gap.csv) | [finwire Poland-EU Power Price Gap](https://finwire.pl/ceny-pradu-w-europie) | % of EU average | half-year | [v1](https://finwire.pl/ceny-pradu-w-europie#metoda) |
| [`finwire_eu_youth_unemployment_ratio.csv`](indices/finwire_eu_youth_unemployment_ratio.csv) | [finwire Youth Unemployment Multiplier](https://finwire.pl/bezrobocie-w-europie) | times | month | [v1](https://finwire.pl/bezrobocie-w-europie#metoda) |
| [`finwire_eur_12m_percentile.csv`](indices/finwire_eur_12m_percentile.csv) | [finwire Euro Year Position](https://finwire.pl/prognoza-kursu-euro) | % | day | [v1](https://finwire.pl/prognoza-kursu-euro#ostatnie-miesiace) |
| [`finwire_ev_charger_occupancy.csv`](indices/finwire_ev_charger_occupancy.csv) | [finwire Charger Occupancy](https://finwire.pl/oblozenie-ladowarek) | % | week | [v2](https://finwire.pl/oblozenie-ladowarek#metoda) |
| [`finwire_ev_charger_reliability.csv`](indices/finwire_ev_charger_reliability.csv) | [finwire Charger Reliability](https://finwire.pl/rankingi/sieci-ladowania) | % | day | [v1](https://finwire.pl/rankingi/sieci-ladowania#jak-liczymy) |
| [`finwire_ev_charging_coverage.csv`](indices/finwire_ev_charging_coverage.csv) | [finwire Charger Density](https://finwire.pl/samochody-elektryczne) | per 1,000 BEV and PHEV cars | month | [v1](https://finwire.pl/samochody-elektryczne#ladowarki) |
| [`finwire_ev_charging_price_index.csv`](indices/finwire_ev_charging_price_index.csv) | [finwire Charging Price Index](https://finwire.pl/ceny-ladowania) | PLN/kWh | month | [v1](https://finwire.pl/ceny-ladowania#metoda) |
| [`finwire_ev_fast_coverage.csv`](indices/finwire_ev_fast_coverage.csv) | [finwire Ultra-Fast Charger Coverage](https://finwire.pl/szybkie-ladowarki) | % | day | [v1](https://finwire.pl/szybkie-ladowarki#metoda) |
| [`finwire_ev_infrastructure_growth.csv`](indices/finwire_ev_infrastructure_growth.csv) | [finwire Charger Growth](https://finwire.pl/mapa-ladowarek) | % | month | [v1](https://finwire.pl/mapa-ladowarek#przyrost) |
| [`finwire_ev_share_new_cars.csv`](indices/finwire_ev_share_new_cars.csv) | [finwire EV Share of New Cars](https://finwire.pl/samochody-elektryczne) | % | year | [v1](https://finwire.pl/samochody-elektryczne#metoda) |
| [`finwire_family_allowance_real.csv`](indices/finwire_family_allowance_real.csv) | [finwire Real Family Allowance](https://finwire.pl/swiadczenia-rodzinne) | PLN | month | [v1](https://finwire.pl/swiadczenia-rodzinne#realna-wartosc) |
| [`finwire_fixed_cost_burden.csv`](indices/finwire_fixed_cost_burden.csv) | [finwire Household Fixed Costs](https://finwire.pl/indeksy/sztywne-koszty-gospodarstwa) | % | month | [v1](https://finwire.pl/indeksy/sztywne-koszty-gospodarstwa#metoda) |
| [`finwire_fixed_rate_premium.csv`](indices/finwire_fixed_rate_premium.csv) | [finwire Fixed Rate Premium](https://finwire.pl/indeksy/ryzyko-raty) | pp | day | [v1](https://finwire.pl/indeksy/ryzyko-raty#metoda) |
| [`finwire_forecast_accuracy.csv`](indices/finwire_forecast_accuracy.csv) | [finwire Forecast Accuracy](https://finwire.pl/prognozy-dla-polski#trafnosc) | pp | year | [v1](https://finwire.pl/prognozy-dla-polski#metoda) |
| [`finwire_free_loan_limit.csv`](indices/finwire_free_loan_limit.csv) | [finwire Free Loan Limit](https://finwire.pl/rankingi/pozyczki-pozabankowe) | PLN | day | [v1](https://finwire.pl/rankingi/pozyczki-pozabankowe#warstwa-rynku) |
| [`finwire_fuelcast_diesel_3m.csv`](indices/finwire_fuelcast_diesel_3m.csv) | [Finwire Fuelcast: diesel in 3 months](https://finwire.pl/prognoza-cen-paliw) | PLN/l | day | [v2](https://finwire.pl/prognoza-cen-paliw#metoda) |
| [`finwire_fuelcast_lpg_3m.csv`](indices/finwire_fuelcast_lpg_3m.csv) | [Finwire Fuelcast: LPG in 3 months](https://finwire.pl/prognoza-cen-paliw) | PLN/l | day | [v2](https://finwire.pl/prognoza-cen-paliw#metoda) |
| [`finwire_fuelcast_pb95_3m.csv`](indices/finwire_fuelcast_pb95_3m.csv) | [Finwire Fuelcast: 95 petrol in 3 months](https://finwire.pl/prognoza-cen-paliw) | PLN/l | day | [v2](https://finwire.pl/prognoza-cen-paliw#metoda) |
| [`finwire_fund_flows_index.csv`](indices/finwire_fund_flows_index.csv) | [finwire Fund Flows Index](https://finwire.pl/fundusze-inwestycyjne) | % | month | [v1](https://finwire.pl/fundusze-inwestycyjne#metoda) |
| [`finwire_fxcast_chf_3m.csv`](indices/finwire_fxcast_chf_3m.csv) | [Finwire FXcast: franc range in 3 months](https://finwire.pl/prognoza-kursu-franka) | % | day | [v1](https://finwire.pl/prognoza-kursu-franka#metoda) |
| [`finwire_fxcast_czk_3m.csv`](indices/finwire_fxcast_czk_3m.csv) | [Finwire FXcast: Czech koruna range in 3 months](https://finwire.pl/prognoza-kursu-korony-czeskiej) | % | day | [v1](https://finwire.pl/prognoza-kursu-korony-czeskiej#metoda) |
| [`finwire_fxcast_eur_3m.csv`](indices/finwire_fxcast_eur_3m.csv) | [Finwire FXcast: euro range in 3 months](https://finwire.pl/prognoza-kursu-euro) | % | day | [v1](https://finwire.pl/prognoza-kursu-euro#metoda) |
| [`finwire_fxcast_gbp_3m.csv`](indices/finwire_fxcast_gbp_3m.csv) | [Finwire FXcast: pound range in 3 months](https://finwire.pl/prognoza-kursu-funta) | % | day | [v1](https://finwire.pl/prognoza-kursu-funta#metoda) |
| [`finwire_fxcast_huf_3m.csv`](indices/finwire_fxcast_huf_3m.csv) | [Finwire FXcast: Hungarian forint range in 3 months](https://finwire.pl/prognoza-kursu-forinta) | % | day | [v1](https://finwire.pl/prognoza-kursu-forinta#metoda) |
| [`finwire_fxcast_jpy_3m.csv`](indices/finwire_fxcast_jpy_3m.csv) | [Finwire FXcast: Japanese yen range in 3 months](https://finwire.pl/prognoza-kursu-jena) | % | day | [v1](https://finwire.pl/prognoza-kursu-jena#metoda) |
| [`finwire_fxcast_nok_3m.csv`](indices/finwire_fxcast_nok_3m.csv) | [Finwire FXcast: Norwegian krone range in 3 months](https://finwire.pl/prognoza-kursu-korony-norweskiej) | % | day | [v1](https://finwire.pl/prognoza-kursu-korony-norweskiej#metoda) |
| [`finwire_fxcast_sek_3m.csv`](indices/finwire_fxcast_sek_3m.csv) | [Finwire FXcast: Swedish krone range in 3 months](https://finwire.pl/prognoza-kursu-korony-szwedzkiej) | % | day | [v1](https://finwire.pl/prognoza-kursu-korony-szwedzkiej#metoda) |
| [`finwire_fxcast_usd_3m.csv`](indices/finwire_fxcast_usd_3m.csv) | [Finwire FXcast: dollar range in 3 months](https://finwire.pl/prognoza-kursu-dolara) | % | day | [v1](https://finwire.pl/prognoza-kursu-dolara#metoda) |
| [`finwire_gas_region_spread.csv`](indices/finwire_gas_region_spread.csv) | [finwire Gas Price Regional Spread](https://finwire.pl/ceny-gazu) | PLN/kWh | year | [v1](https://finwire.pl/ceny-gazu#rok-po-roku) |
| [`finwire_gmina_spending_per_capita.csv`](indices/finwire_gmina_spending_per_capita.csv) | [finwire Municipal Spending per Resident](https://finwire.pl/budzet-gminy) | PLN per resident | year | [v1](https://finwire.pl/budzet-gminy#metoda) |
| [`finwire_gold_avg_change.csv`](indices/finwire_gold_avg_change.csv) | [finwire Gold Average Price Change](https://finwire.pl/zloto) | % | year | [v1](https://finwire.pl/zloto#rok-po-roku) |
| [`finwire_gold_silver_ratio.csv`](indices/finwire_gold_silver_ratio.csv) | [finwire Gold to Silver Ratio](https://finwire.pl/srebro) | ounces of silver per ounce of gold | month | [v1](https://finwire.pl/srebro#metodologia) |
| [`finwire_goldcast_3m.csv`](indices/finwire_goldcast_3m.csv) | [Finwire Goldcast: price of 1 g of gold in 3 months](https://finwire.pl/prognoza-ceny-zlota) | PLN | day | [v1](https://finwire.pl/prognoza-ceny-zlota#metoda) |
| [`finwire_health_contribution_forecast.csv`](indices/finwire_health_contribution_forecast.csv) | [finwire Health Contribution Forecast](https://finwire.pl/ubezpieczenie-zdrowotne) | PLN | quarter | [v1](https://finwire.pl/ubezpieczenie-zdrowotne#predykcja) |
| [`finwire_heat_price.csv`](indices/finwire_heat_price.csv) | [finwire Heat Price](https://finwire.pl/indeksy/cena-ciepla) | PLN/kWh | day | [v1](https://finwire.pl/indeksy/cena-ciepla#metoda) |
| [`finwire_heating_season_cost.csv`](indices/finwire_heating_season_cost.csv) | [finwire Heating Season Cost](https://finwire.pl/sezon-grzewczy) | PLN per season | day | [v1](https://finwire.pl/sezon-grzewczy#koszt-sezonu) |
| [`finwire_heating_season_index.csv`](indices/finwire_heating_season_index.csv) | [finwire Heating Season Cold Index](https://finwire.pl/sezon-grzewczy) | index | day | [v1](https://finwire.pl/sezon-grzewczy#metoda) |
| [`finwire_house_build_cost.csv`](indices/finwire_house_build_cost.csv) | [finwire House Building Cost](https://finwire.pl/koszt-budowy-domu) | PLN | quarter | [v1](https://finwire.pl/koszt-budowy-domu#dom-120-m2) |
| [`finwire_household_inflation_index.csv`](indices/finwire_household_inflation_index.csv) | [finwire Household Inflation](https://finwire.pl/indeksy/inflacja-gospodarstw-domowych) | % | month | [v1](https://finwire.pl/indeksy/inflacja-gospodarstw-domowych#metoda) |
| [`finwire_household_invested_share.csv`](indices/finwire_household_invested_share.csv) | [finwire Working Savings Share](https://finwire.pl/oszczednosci-polakow) | % of assets | quarter | [v1](https://finwire.pl/oszczednosci-polakow#metoda) |
| [`finwire_housing_affordability_barometer.csv`](indices/finwire_housing_affordability_barometer.csv) | [finwire Housing Affordability Barometer](https://finwire.pl/barometr-dostepnosci-mieszkania) | m² | month | [v1](https://finwire.pl/barometr-dostepnosci-mieszkania#metodologia) |
| [`finwire_housing_carry.csv`](indices/finwire_housing_carry.csv) | [finwire Housing Carry](https://finwire.pl/indeksy/carry-nieruchomosci) | pp | month | [v1](https://finwire.pl/indeksy/carry-nieruchomosci#metoda) |
| [`finwire_housing_permits_index.csv`](indices/finwire_housing_permits_index.csv) | [finwire Building Permits Index](https://finwire.pl/pozwolenia-na-budowe) | decisions (12 months) | month | [v1](https://finwire.pl/pozwolenia-na-budowe#metoda) |
| [`finwire_housing_pressure.csv`](indices/finwire_housing_pressure.csv) | [finwire Housing Demographic Pressure](https://finwire.pl/indeksy/presja-demograficzna) | persons per dwelling | year | [v1](https://finwire.pl/indeksy/presja-demograficzna#metoda) |
| [`finwire_housing_valuation_gap.csv`](indices/finwire_housing_valuation_gap.csv) | [Finwire Housecast](https://finwire.pl/prognoza-cen-mieszkan) | % | quarter | [v1](https://finwire.pl/prognoza-cen-mieszkan#finwire-housecast-metoda) |
| [`finwire_hurtcast_diesel.csv`](indices/finwire_hurtcast_diesel.csv) | [Finwire Hurtcast: diesel](https://finwire.pl/hurtowe-ceny-paliw) | PLN/l | day | [v1](https://finwire.pl/hurtowe-ceny-paliw#metoda) |
| [`finwire_hurtcast_pb95.csv`](indices/finwire_hurtcast_pb95.csv) | [Finwire Hurtcast: 95 petrol](https://finwire.pl/hurtowe-ceny-paliw) | PLN/l | day | [v1](https://finwire.pl/hurtowe-ceny-paliw#metoda) |
| [`finwire_ike_ikze_avg_balance.csv`](indices/finwire_ike_ikze_avg_balance.csv) | [finwire Average IKE and IKZE Balance](https://finwire.pl/kalkulatory/ike-ikze) | PLN | half-year | [v1](https://finwire.pl/kalkulatory/ike-ikze#rynek-ike-ikze-metoda) |
| [`finwire_knf_warnings_monitor.csv`](indices/finwire_knf_warnings_monitor.csv) | [finwire KNF Warnings Monitor](https://finwire.pl/ostrzezenia-knf) | entries | week | [v1](https://finwire.pl/ostrzezenia-knf#metoda) |
| [`finwire_legal_calendar.csv`](indices/finwire_legal_calendar.csv) | [finwire Personal Finance Calendar](https://finwire.pl/kalendarz-zmian) | count | day | [v1](https://finwire.pl/kalendarz-zmian#metodologia) |
| [`finwire_life_avg_premium.csv`](indices/finwire_life_avg_premium.csv) | [finwire Average Life Insurance Premium](https://finwire.pl/ubezpieczenie-na-zycie) | PLN | quarter | [v1](https://finwire.pl/ubezpieczenie-na-zycie#metoda-skladki) |
| [`finwire_local_tax_squeeze.csv`](indices/finwire_local_tax_squeeze.csv) | [finwire Municipal Fiscal Squeeze](https://finwire.pl/najbogatsze-gminy#nozyce-fiskalne) | % | year | [v1](https://finwire.pl/najbogatsze-gminy#nozyce-fiskalne-metoda) |
| [`finwire_location_premium.csv`](indices/finwire_location_premium.csv) | [finwire Location Premium](https://finwire.pl/ceny-mieszkan/warszawa#premia-za-okolice) | % | quarter | [v1](https://finwire.pl/ceny-mieszkan/warszawa#premia-za-okolice-metoda) |
| [`finwire_lpg_share_pb95.csv`](indices/finwire_lpg_share_pb95.csv) | [finwire LPG vs Petrol](https://finwire.pl/ceny-paliw#lpg) | % of the Pb95 price per litre | week | [v1](https://finwire.pl/ceny-paliw#lpg) |
| [`finwire_mortgage_barometer.csv`](indices/finwire_mortgage_barometer.csv) | [finwire Mortgage Barometer](https://finwire.pl/barometr-kredytu-hipotecznego) | % | day | [v2](https://finwire.pl/barometr-kredytu-hipotecznego#metoda) |
| [`finwire_mortgage_cost_barometer.csv`](indices/finwire_mortgage_cost_barometer.csv) | [finwire Mortgage Cost Barometer](https://finwire.pl/barometr-kosztu-kredytu-hipotecznego) | PLN/month | month | [v1](https://finwire.pl/barometr-kosztu-kredytu-hipotecznego#metodologia) |
| [`finwire_new_business_ratio.csv`](indices/finwire_new_business_ratio.csv) | [finwire New Business Ratio](https://finwire.pl/finanse-firmy) | per 100 closures | month | [v1](https://finwire.pl/finanse-firmy#nowe-firmy) |
| [`finwire_new_companies_pulse.csv`](indices/finwire_new_companies_pulse.csv) | [finwire New Companies Pulse](https://finwire.pl/finanse-firmy) | % y/y | month | [v1](https://finwire.pl/finanse-firmy#nowe-spolki) |
| [`finwire_next_year_limits.csv`](indices/finwire_next_year_limits.csv) | [finwire Next Year Limits](https://finwire.pl/indeksy/limity-na-przyszly-rok) | % | day | [v1](https://finwire.pl/indeksy/limity-na-przyszly-rok#metoda) |
| [`finwire_nowcast.csv`](indices/finwire_nowcast.csv) | [Finwire Nowcast](https://finwire.pl/nowcast) | % | month | [v1](https://finwire.pl/nowcast#metodologia) |
| [`finwire_npl_forecast.csv`](indices/finwire_npl_forecast.csv) | [finwire Leading Credit Stress](https://finwire.pl/mapa-stresu-kredytowego#kredyty-zagrozone) | % | month | [v1](https://finwire.pl/mapa-stresu-kredytowego#kredyty-zagrozone-metoda) |
| [`finwire_oc_avg_premium.csv`](indices/finwire_oc_avg_premium.csv) | [finwire Average Motor TPL Premium](https://finwire.pl/ubezpieczenia/srednia-cena-oc) | PLN | quarter | [v1](https://finwire.pl/ubezpieczenia/srednia-cena-oc#metoda) |
| [`finwire_oecd_pension_gap.csv`](indices/finwire_oecd_pension_gap.csv) | [finwire Polish Pension vs OECD](https://finwire.pl/prognoza-emerytury) | pp | year | [v1](https://finwire.pl/prognoza-emerytury#na-tle-oecd) |
| [`finwire_oecd_tax_wedge_gap.csv`](indices/finwire_oecd_tax_wedge_gap.csv) | [finwire Polish Tax Wedge vs OECD](https://finwire.pl/zarobki/europa) | pp | year | [v1](https://finwire.pl/zarobki/europa#klin-oecd) |
| [`finwire_ofe_vs_subaccount_10y.csv`](indices/finwire_ofe_vs_subaccount_10y.csv) | [finwire OFE vs ZUS Subaccount Gap](https://finwire.pl/ofe) | pp | half-year | [v1](https://finwire.pl/ofe#ofe-metoda) |
| [`finwire_offer_ticker.csv`](indices/finwire_offer_ticker.csv) | [finwire Offer Change Ticker](https://finwire.pl/zmiany-ofert) | count | day | [v1](https://finwire.pl/zmiany-ofert#metoda) |
| [`finwire_pension_forecast.csv`](indices/finwire_pension_forecast.csv) | [finwire Pension Forecast](https://finwire.pl/prognoza-emerytury) | % | year | [v1](https://finwire.pl/prognoza-emerytury#metodologia) |
| [`finwire_pension_wage_ratio.csv`](indices/finwire_pension_wage_ratio.csv) | [finwire Pension to Wage](https://finwire.pl/przecietna-emerytura) | % | month | [v1](https://finwire.pl/przecietna-emerytura#metoda) |
| [`finwire_pit_per_capita.csv`](indices/finwire_pit_per_capita.csv) | [finwire PIT per Resident](https://finwire.pl/najbogatsze-gminy#podatek-pit) | PLN | year | [v1](https://finwire.pl/najbogatsze-gminy#podatek-pit-metoda) |
| [`finwire_pit_top_bracket_multiplier.csv`](indices/finwire_pit_top_bracket_multiplier.csv) | [finwire Top PIT Bracket Multiplier](https://finwire.pl/rozliczenie-pit#pit-w-liczbach) | times | year | [v1](https://finwire.pl/rozliczenie-pit#pit-w-liczbach-metoda) |
| [`finwire_pl_de_yield_spread.csv`](indices/finwire_pl_de_yield_spread.csv) | [finwire Poland-Germany Borrowing Cost Gap](https://finwire.pl/rentownosci-obligacji#roznica-polska-niemcy) | pp | month | [v1](https://finwire.pl/rentownosci-obligacji#roznica-polska-niemcy-metoda) |
| [`finwire_poland_rating.csv`](indices/finwire_poland_rating.csv) | [finwire Poland Rating](https://finwire.pl/dlug-publiczny) | notches | year | [v1](https://finwire.pl/dlug-publiczny#rating) |
| [`finwire_policy_rate_rank.csv`](indices/finwire_policy_rate_rank.csv) | [finwire NBP Rate Position](https://finwire.pl/stopy-procentowe) | rank | month | [v1](https://finwire.pl/stopy-procentowe#stopa-nbp-na-tle-swiata) |
| [`finwire_power_price_index.csv`](indices/finwire_power_price_index.csv) | [finwire Power Price Index](https://finwire.pl/ceny-pradu-jutro) | PLN/MWh | day | [v1](https://finwire.pl/ceny-pradu-jutro#metoda) |
| [`finwire_ppk_avg_account.csv`](indices/finwire_ppk_avg_account.csv) | [finwire Average PPK Account](https://finwire.pl/kalkulatory/ppk) | PLN | month | [v1](https://finwire.pl/kalkulatory/ppk#ppk-w-liczbach) |
| [`finwire_price_gap_index.csv`](indices/finwire_price_gap_index.csv) | [finwire Price Gap Index](https://finwire.pl/indeksy/luka-cenowa) | % | quarter | [v1](https://finwire.pl/indeksy/luka-cenowa#metoda) |
| [`finwire_property_tax_cap.csv`](indices/finwire_property_tax_cap.csv) | [finwire Residential Property Tax Cap](https://finwire.pl/kalkulatory/podatek-od-nieruchomosci#przyszly-rok) | PLN/m² | year | [v1](https://finwire.pl/kalkulatory/podatek-od-nieruchomosci#przyszly-rok-metoda) |
| [`finwire_prosumer_gap.csv`](indices/finwire_prosumer_gap.csv) | [finwire Prosumer Gap](https://finwire.pl/rcem) | % of the grid price per kWh | month | [v1](https://finwire.pl/rcem#metoda) |
| [`finwire_public_debt_per_capita.csv`](indices/finwire_public_debt_per_capita.csv) | [finwire Debt per Person](https://finwire.pl/dlug-publiczny) | PLN | month | [v1](https://finwire.pl/dlug-publiczny#metoda) |
| [`finwire_public_tender_to_deeds.csv`](indices/finwire_public_tender_to_deeds.csv) | [finwire Public Flat Tender Index](https://finwire.pl/okazje-nieruchomosci/przetargi) | % | month | [v1](https://finwire.pl/okazje-nieruchomosci/przetargi#metoda) |
| [`finwire_purchasing_power_barometer.csv`](indices/finwire_purchasing_power_barometer.csv) | [finwire Zloty Purchasing Power Barometer](https://finwire.pl/barometr-sily-nabywczej-zlotowki) | PLN | month | [v2](https://finwire.pl/barometr-sily-nabywczej-zlotowki#metodologia) |
| [`finwire_quarters_without_recession.csv`](indices/finwire_quarters_without_recession.csv) | [finwire Quarters Without Recession](https://finwire.pl/pkb) | quarters | quarter | [v1](https://finwire.pl/pkb#metoda) |
| [`finwire_rate_risk_gauge.csv`](indices/finwire_rate_risk_gauge.csv) | [finwire Payment Risk](https://finwire.pl/indeksy/ryzyko-raty) | % | day | [v1](https://finwire.pl/indeksy/ryzyko-raty#metoda) |
| [`finwire_rcn_price_index.csv`](indices/finwire_rcn_price_index.csv) | [finwire Transaction Price Index](https://finwire.pl/raporty/indeks-cen-transakcyjnych) | PLN/m² | quarter | [v1](https://finwire.pl/raporty/indeks-cen-transakcyjnych#metodologia) |
| [`finwire_real_avg_deposit_rate.csv`](indices/finwire_real_avg_deposit_rate.csv) | [finwire Real Average Deposit Rate](https://finwire.pl/indeksy/lokaty) | pp | year | [v1](https://finwire.pl/indeksy/lokaty#srednie-oprocentowanie-lokat-metoda) |
| [`finwire_real_deposit_rate_barometer.csv`](indices/finwire_real_deposit_rate_barometer.csv) | [finwire Deposit Profitability Barometer](https://finwire.pl/barometr-oplacalnosci-lokat) | pp | month | [v2](https://finwire.pl/barometr-oplacalnosci-lokat#metodologia) |
| [`finwire_resort_fee_family_week.csv`](indices/finwire_resort_fee_family_week.csv) | [finwire Family Week Resort Fee](https://finwire.pl/oplaty-lokalne#oplata-miejscowa) | PLN | year | [v1](https://finwire.pl/oplaty-lokalne#metoda) |
| [`finwire_retail_bond_premium.csv`](indices/finwire_retail_bond_premium.csv) | [finwire Treasury Bond Premium](https://finwire.pl/indeksy/premia-obligacji-skarbowych) | pp | month | [v1](https://finwire.pl/indeksy/premia-obligacji-skarbowych#metoda) |
| [`finwire_rkm_offer_fit.csv`](indices/finwire_rkm_offer_fit.csv) | [finwire Flats Within the No-Deposit Loan Limit](https://finwire.pl/kredyt-bez-wkladu-wlasnego) | % | day | [v1](https://finwire.pl/kredyt-bez-wkladu-wlasnego#limity-cen-m2) |
| [`finwire_savings_bond_sales.csv`](indices/finwire_savings_bond_sales.csv) | [finwire Savings Bond Counter](https://finwire.pl/obligacje-skarbowe) | PLN bn | month | [v1](https://finwire.pl/obligacje-skarbowe#sprzedaz-obligacji) |
| [`finwire_savings_rate_index.csv`](indices/finwire_savings_rate_index.csv) | [finwire Savings Account Index](https://finwire.pl/indeksy/konta-oszczednosciowe) | % | month | [v1](https://finwire.pl/indeksy/konta-oszczednosciowe#metoda) |
| [`finwire_shopping_basket_index.csv`](indices/finwire_shopping_basket_index.csv) | [finwire Shopping Basket](https://finwire.pl/ceny-w-sklepach) | PLN | month | [v1](https://finwire.pl/ceny-w-sklepach#metoda) |
| [`finwire_suburban_discount.csv`](indices/finwire_suburban_discount.csv) | [finwire Suburban Discount](https://finwire.pl/najtansze-mieszkania-w-polsce#rabat-podmiejski) | % | quarter | [v1](https://finwire.pl/najtansze-mieszkania-w-polsce#rabat-podmiejski-metoda) |
| [`finwire_tax_rulings_pulse.csv`](indices/finwire_tax_rulings_pulse.csv) | [finwire Tax Rulings Pulse](https://finwire.pl/rozliczenie-pit) | rulings | week | [v1](https://finwire.pl/rozliczenie-pit#interpretacje-metoda) |
| [`finwire_teacher_median_ratio.csv`](indices/finwire_teacher_median_ratio.csv) | [finwire Teacher Pay to Median Wage](https://finwire.pl/kalkulatory/zarobki-nauczyciel) | % of median | month | [v1](https://finwire.pl/kalkulatory/zarobki-nauczyciel#na-tle-mediany) |
| [`finwire_tourism_pressure.csv`](indices/finwire_tourism_pressure.csv) | [finwire Tourism Pressure](https://finwire.pl/najem-krotkoterminowy) | per 1,000 residents | year | [v1](https://finwire.pl/najem-krotkoterminowy#presja-turystyczna) |
| [`finwire_us_debt_per_second.csv`](indices/finwire_us_debt_per_second.csv) | [finwire US Debt Counter](https://finwire.pl/gospodarka-usa) | USD/s | day | [v1](https://finwire.pl/gospodarka-usa#licznik-dlugu-usa) |
| [`finwire_us_real_wage_growth.csv`](indices/finwire_us_real_wage_growth.csv) | [finwire US Real Wages](https://finwire.pl/gospodarka-usa) | pp | month | [v1](https://finwire.pl/gospodarka-usa#realne-place-w-usa) |
| [`finwire_waste_fee_pl.csv`](indices/finwire_waste_fee_pl.csv) | [finwire Waste Fee](https://finwire.pl/kalkulatory/oplata-za-smieci) | PLN per person per month | year | [v1](https://finwire.pl/kalkulatory/oplata-za-smieci) |
| [`finwire_zlomcast_copper.csv`](indices/finwire_zlomcast_copper.csv) | [Finwire Zlomcast: copper scrap import price](https://finwire.pl/cena-zlomu) | PLN | month | [v1](https://finwire.pl/cena-zlomu#metoda) |

## `estimates/next-year-limits.csv`

One row per item and target year. Rows for past target years stay in the file with their last state.

| Column | Type | Description |
|---|---|---|
| `key` | text | item key (see Items) |
| `name_pl` | text | item name in Polish |
| `name_en` | text | item name in English |
| `target_year` | integer | year in which the value applies |
| `unit` | text | `pln` (PLN) or `index` (index in %, 100 = no change) |
| `stage` | text | stage (see Stages) |
| `value` | number | headline value: the official figure when published, otherwise the estimate |
| `low` | number | lower bound of the 80% interval of the estimate; equal to the value for an official figure |
| `high` | number | upper bound of the 80% interval of the estimate |
| `projection` | number | estimate from the statutory formula, kept after the official figure is published |
| `official_value` | number | figure from the legal act or official announcement |
| `official_source` | text | act or announcement the official figure comes from (Polish citation) |
| `official_url` | URL | text of the act |
| `effective_from` | date | date from which the value applies |
| `estimate_before_official` | number | our estimate on the day before the official figure was published |
| `estimate_before_official_as_of` | date | date of that estimate |
| `as_of` | date | date of the data the row was computed on |
| `legal_basis` | text | legal basis of the formula (Polish citation with the Journal of Laws reference) |
| `legal_basis_url` | URL | text of the statute |
| `page_url` | URL | finwire.pl page with this item (in Polish) |

### Stages

| `stage` | Meaning |
|---|---|
| `estimate` | estimate from the statutory formula on the data available on `as_of` |
| `draft` | figure from the government draft |
| `announced` | figure announced (for limits in euro: the NBP exchange rate is known), before the effective date |
| `in_force` | figure in force from `effective_from` |

### Items

| `key` | Item | Unit | Legal basis (Polish citation) |
|---|---|---|---|
| `pension_indexation` | [Pension indexation rate](https://finwire.pl/waloryzacja-emerytur) | index in % (100 = no change) | [art. 89 ust. 1-2, ustawa o emeryturach i rentach z FUS (Dz.U. 2026 poz. 1533)](https://api.sejm.gov.pl/eli/acts/DU/2026/1533/text.pdf) |
| `min_pension` | [Minimum pension](https://finwire.pl/waloryzacja-emerytur) | PLN | [art. 88 ust. 2 i art. 94 ust. 2, ustawa o emeryturach i rentach z FUS (Dz.U. 2026 poz. 1533)](https://api.sejm.gov.pl/eli/acts/DU/2026/1533/text.pdf) |
| `min_wage` | [Minimum wage](https://finwire.pl/placa-minimalna) | PLN | [art. 5 ust. 1 i 4, ustawa o minimalnym wynagrodzeniu za pracę (Dz.U. 2024 poz. 1773)](https://api.sejm.gov.pl/eli/acts/DU/2024/1773/text.pdf) |
| `min_hourly` | [Minimum hourly rate](https://finwire.pl/placa-minimalna) | PLN | [art. 2 ust. 3a i art. 5a, ustawa o minimalnym wynagrodzeniu za pracę (Dz.U. 2024 poz. 1773)](https://api.sejm.gov.pl/eli/acts/DU/2024/1773/text.pdf) |
| `zus_preferential_base` | [Preferential ZUS contribution base](https://finwire.pl/kalkulatory/skladki-zus) | PLN | [art. 18a ust. 1, ustawa o systemie ubezpieczeń społecznych (Dz.U. 2026 poz. 1474)](https://api.sejm.gov.pl/eli/acts/DU/2026/1474/text.pdf) |
| `prognosed_wage` | [Projected average wage](https://finwire.pl/stawki-i-limity) | PLN | [art. 19 ust. 1 i 10, ustawa o systemie ubezpieczeń społecznych (Dz.U. 2026 poz. 1474)](https://api.sejm.gov.pl/eli/acts/DU/2026/1474/text.pdf) |
| `ike` | [IKE contribution limit](https://finwire.pl/kalkulatory/ike-ikze) | PLN | [art. 13 ust. 1 i 1a, ustawa o IKE i IKZE (Dz.U. 2026 poz. 91)](https://api.sejm.gov.pl/eli/acts/DU/2026/91/text.pdf) |
| `ikze` | [IKZE contribution limit](https://finwire.pl/kalkulatory/ike-ikze) | PLN | [art. 13a ust. 1 i 2, ustawa o IKE i IKZE (Dz.U. 2026 poz. 91)](https://api.sejm.gov.pl/eli/acts/DU/2026/91/text.pdf) |
| `ikze_self_employed` | [IKZE contribution limit for the self-employed](https://finwire.pl/kalkulatory/ike-ikze) | PLN | [art. 13a ust. 1a i 2, ustawa o IKE i IKZE (Dz.U. 2026 poz. 91)](https://api.sejm.gov.pl/eli/acts/DU/2026/91/text.pdf) |
| `pension_base_cap_30x` | [Annual cap on the ZUS pension contribution base (30x)](https://finwire.pl/kalkulatory/skladki-zus) | PLN | [art. 19 ust. 1, ustawa o systemie ubezpieczeń społecznych (Dz.U. 2026 poz. 1474)](https://api.sejm.gov.pl/eli/acts/DU/2026/1474/text.pdf) |
| `zus_full_base` | [Standard ZUS contribution base for business owners](https://finwire.pl/kalkulatory/skladki-zus) | PLN | [art. 18 ust. 8, ustawa o systemie ubezpieczeń społecznych (Dz.U. 2026 poz. 1474)](https://api.sejm.gov.pl/eli/acts/DU/2026/1474/text.pdf) |
| `ryczalt_limit` | [Revenue limit for the lump-sum tax](https://finwire.pl/kalkulatory/ryczalt-ewidencjonowany) | PLN | [art. 6 ust. 4 pkt 1 i art. 4 ust. 2, ustawa o zryczałtowanym podatku dochodowym (Dz.U. 2025 poz. 843)](https://api.sejm.gov.pl/eli/acts/DU/2025/843/text.pdf) |
| `cit_small_taxpayer` | [CIT small taxpayer limit](https://finwire.pl/kalkulatory/jdg-czy-spolka) | PLN | [art. 4a pkt 10, ustawa o CIT (Dz.U. 2026 poz. 554)](https://api.sejm.gov.pl/eli/acts/DU/2026/554/text.pdf) |
| `vat_small_taxpayer` | [VAT small taxpayer limit](https://finwire.pl/stawki-i-limity) | PLN | [art. 2 pkt 25, ustawa o VAT (Dz.U. 2026 poz. 1263)](https://api.sejm.gov.pl/eli/acts/DU/2026/1263/text.pdf) |
| `pit_small_taxpayer` | [PIT small taxpayer limit](https://finwire.pl/kalkulatory/forma-opodatkowania) | PLN | [art. 5a pkt 20, ustawa o PIT (Dz.U. 2026 poz. 592)](https://api.sejm.gov.pl/eli/acts/DU/2026/592/text.pdf) |
| `depreciation_de_minimis` | [One-off de minimis depreciation limit](https://finwire.pl/stawki-i-limity) | PLN | [art. 22k ust. 7 i 10, ustawa o PIT (Dz.U. 2026 poz. 592)](https://api.sejm.gov.pl/eli/acts/DU/2026/592/text.pdf) |
| `full_accounting_threshold` | [Full accounting threshold](https://finwire.pl/kalkulatory/forma-opodatkowania) | PLN | [art. 2 ust. 1 pkt 2 i ust. 3, ustawa o rachunkowości (Dz.U. 2026 poz. 522)](https://api.sejm.gov.pl/eli/acts/DU/2026/522/text.pdf) |
| `kks_offence_threshold` | [Petty fiscal offence threshold](https://finwire.pl/stawki-i-limity) | PLN | [art. 53 § 3, Kodeks karny skarbowy (Dz.U. 2025 poz. 633)](https://api.sejm.gov.pl/eli/acts/DU/2025/633/text.pdf) |

## `estimates/next-year-limits-path.csv`

Estimate of each item day by day, ascending by `as_of`.

| Column | Type | Description |
|---|---|---|
| `key` | text | item key |
| `target_year` | integer | target year |
| `as_of` | date | date of the data behind the estimate |
| `value` | number | estimate, or the official figure on that day |
| `low` | number | lower bound of the 80% interval (empty after the official figure) |
| `high` | number | upper bound of the 80% interval (empty after the official figure) |
| `stage` | text | stage on that day |

## `estimates/next-year-limits-accuracy.csv`

Estimates made on the data available on a given day in past years, against the official figure.

| Column | Type | Description |
|---|---|---|
| `key` | text | item key |
| `target_year` | integer | target year |
| `horizon` | text | when the estimate was made (see Horizons) |
| `as_of` | date | date of the data behind the estimate |
| `projected` | number | estimate |
| `low` | number | lower bound of the 80% interval of the estimate |
| `high` | number | upper bound of the 80% interval of the estimate |
| `actual` | number | official figure |

### Horizons

| `horizon` | Meaning |
|---|---|
| `june` | end of June of the previous year |
| `september` | end of September of the previous year |
| `december` | end of December of the previous year |
| `full_data` | all input data published (February of the target year) |
