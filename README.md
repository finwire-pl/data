# finwire data - Polish financial indices and estimates (CSV)

**finwire data is the full CSV history of the finwire.pl indices (`finwire_*`) for Poland: 142 indices, including 24 forecasts and model estimates, plus finwire.pl estimates of next-year statutory limits and rates.** One file per index, a catalog with English and Polish names, a data dictionary and a Frictionless Data Package descriptor. Built and maintained by [finwire.pl](https://finwire.pl).

[![Data license](https://img.shields.io/badge/data-CC%20BY%204.0-orange)](https://creativecommons.org/licenses/by/4.0/)
[![Data Package](https://img.shields.io/badge/Frictionless-Data%20Package-3b82f6)](datapackage.json)
[![API](https://img.shields.io/badge/API-public--api.finwire.pl-22c55e)](https://public-api.finwire.pl)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25051700.svg)](https://doi.org/10.5281/zenodo.25051700)

- **Catalog:** [`indices.csv`](indices.csv) - one row per index with names, unit, period type, method version, history range, finwire.pl page and sources
- **History:** `indices/<id>.csv` - `period`, `value`, `method_version`
- **Format:** CSV, UTF-8, comma separator, decimal point, header in the first row, empty cell = no value
- **Data dictionary:** [DATA_DICTIONARY.md](DATA_DICTIONARY.md) - columns, units and periods of every file
- **License:** [CC BY 4.0](LICENSE) - cite finwire.pl and link to the index page
- **API and MCP server:** [public-api.finwire.pl](https://public-api.finwire.pl) (`/v1/finwire-index/{id}`), OpenAPI specification and MCP docs: [finwire-pl/api](https://github.com/finwire-pl/api)

---

## Contents

- [Files](#files)
- [How to cite](#how-to-cite)
- [Indices](#indices)
- [Forecasts and estimates](#forecasts-and-estimates)
- [Data via API](#data-via-api)
- [License](#license)

---

## Files

| File | Contents |
|---|---|
| [`indices.csv`](indices.csv) | index catalog: Polish and English name, unit, period type, method version, history range, finwire.pl page, sources |
| `indices/<id>.csv` | history of one index: period, value, method version |
| [`estimates/next-year-limits.csv`](estimates/next-year-limits.csv) | limits and rates for the target year: estimate from the statutory formula, 80% interval, stage, official figure once published |
| [`estimates/next-year-limits-path.csv`](estimates/next-year-limits-path.csv) | how our estimate of each item changed day by day |
| [`estimates/next-year-limits-accuracy.csv`](estimates/next-year-limits-accuracy.csv) | estimates from past years against the official figure |
| [`DATA_DICTIONARY.md`](DATA_DICTIONARY.md) | data dictionary: columns, units and periods of every file |
| [`datapackage.json`](datapackage.json) | machine-readable description in the Frictionless Data Package format |
| [`CITATION.cff`](CITATION.cff) | citation metadata ("Cite this repository" button) |
| [`.zenodo.json`](.zenodo.json) | archive metadata for Zenodo: each quarterly release (`vYYYY.MM`) is archived with a DOI |

---

## How to cite

**Format:** `finwire.pl, <index name>, <index page URL>, CC BY 4.0`

**Example:** finwire.pl, *finwire Credit Capacity Index*, https://finwire.pl/indeksy/zdolnosc-kredytowa, CC BY 4.0.

- Online, link to the index page on finwire.pl (`page_url` in `indices.csv`), not only to this repository.
- In a thesis or paper, add the reading period from the `period` column and the access date.
- A value computed with a different method has a higher number in the `method_version` column.
- To cite the dataset as a whole, use the DOI [10.5281/zenodo.25051700](https://doi.org/10.5281/zenodo.25051700) (all versions; each quarterly release has its own version DOI on Zenodo).

---

## Indices

Index pages on finwire.pl are in Polish; each has the latest reading, a chart, the methodology and sources.

### Credit

| Index | File | Unit | Period | History |
|---|---|---|---|---|
| [finwire Average Pole](https://finwire.pl/przecietny-polak) | [`finwire_average_pole.csv`](indices/finwire_average_pole.csv) | % of net pay | month | 2025-08 - 2026-10 |
| [finwire Borrowing Power Barometer](https://finwire.pl/barometr-zdolnosci-kredytowej) | [`finwire_borrowing_power_barometer.csv`](indices/finwire_borrowing_power_barometer.csv) | PLN | month | 2015-01 - 2026-12 |
| [finwire Business Loan Fee](https://finwire.pl/rankingi/pozyczki-firmowe) | [`finwire_business_loan_fee.csv`](indices/finwire_business_loan_fee.csv) | PLN | day | 2026-11-28 - 2027-01-01 |
| [finwire Consumer Bankruptcy Counter](https://finwire.pl/upadlosc-konsumencka) | [`finwire_consumer_bankruptcies.csv`](indices/finwire_consumer_bankruptcies.csv) | bankruptcies | month | 2015-12 - 2026-09 |
| [finwire Credit Capacity Index](https://finwire.pl/indeksy/zdolnosc-kredytowa) | [`finwire_credit_capacity_index.csv`](indices/finwire_credit_capacity_index.csv) | PLN | month | 2026-11 - 2027-01 |
| [finwire Credit Card Interest Rate](https://finwire.pl/rankingi/karty-kredytowe) | [`finwire_credit_card_rate.csv`](indices/finwire_credit_card_rate.csv) | % | day | 2026-11-28 - 2027-01-01 |
| [finwire Credit Stress Map](https://finwire.pl/mapa-stresu-kredytowego) | [`finwire_credit_stress_index.csv`](indices/finwire_credit_stress_index.csv) | % | day | 2026-10-30 - 2026-12-30 |
| [finwire Fixed Rate Premium](https://finwire.pl/indeksy/ryzyko-raty) | [`finwire_fixed_rate_premium.csv`](indices/finwire_fixed_rate_premium.csv) | pp | day | 2026-11-02 - 2026-12-31 |
| [finwire Free Loan Limit](https://finwire.pl/rankingi/pozyczki-pozabankowe) | [`finwire_free_loan_limit.csv`](indices/finwire_free_loan_limit.csv) | PLN | day | 2026-11-28 - 2027-01-01 |
| [finwire Leading Credit Stress](https://finwire.pl/mapa-stresu-kredytowego#kredyty-zagrozone) | [`finwire_npl_forecast.csv`](indices/finwire_npl_forecast.csv) | % | month | 2021-06 - 2027-04 |
| [finwire Mortgage Barometer](https://finwire.pl/barometr-kredytu-hipotecznego) | [`finwire_mortgage_barometer.csv`](indices/finwire_mortgage_barometer.csv) | % | day | 2026-11-01 - 2026-12-31 |
| [finwire Mortgage Cost Barometer](https://finwire.pl/barometr-kosztu-kredytu-hipotecznego) | [`finwire_mortgage_cost_barometer.csv`](indices/finwire_mortgage_cost_barometer.csv) | PLN/month | month | 2015-01 - 2026-12 |
| [finwire Mortgage Market Indicator](https://finwire.pl/wskaznik-rynku-kredytow) | [`finwire_credit_market_index.csv`](indices/finwire_credit_market_index.csv) | pts | month | 2018-01 - 2026-11 |
| [finwire Payment Risk](https://finwire.pl/indeksy/ryzyko-raty) | [`finwire_rate_risk_gauge.csv`](indices/finwire_rate_risk_gauge.csv) | % | day | 2008-01-31 - 2026-12-31 |

### Savings

| Index | File | Unit | Period | History |
|---|---|---|---|---|
| [finwire Average IKE and IKZE Balance](https://finwire.pl/kalkulatory/ike-ikze) | [`finwire_ike_ikze_avg_balance.csv`](indices/finwire_ike_ikze_avg_balance.csv) | PLN | half-year | 2021-S1 - 2026-S1 |
| [finwire Average PPK Account](https://finwire.pl/kalkulatory/ppk) | [`finwire_ppk_avg_account.csv`](indices/finwire_ppk_avg_account.csv) | PLN | month | 2021-10 - 2026-11 |
| [finwire BFG Guarantee Counter](https://finwire.pl/indeksy) | [`finwire_bfg_guarantee_monitor.csv`](indices/finwire_bfg_guarantee_monitor.csv) | institutions | day | 2021-04-01 - 2026-11-23 |
| [Finwire Bondcast - savings bond rate in the next period](https://finwire.pl/obligacje-skarbowe/oprocentowanie-w-kolejnym-okresie) | [`finwire_bond_next_rate.csv`](indices/finwire_bond_next_rate.csv) | % | month | 2020-01 - 2027-01 |
| [finwire Business Account Cost Without Conditions](https://finwire.pl/rankingi/konta-firmowe) | [`finwire_business_account_cost.csv`](indices/finwire_business_account_cost.csv) | PLN/month | day | 2026-11-28 - 2027-01-01 |
| [finwire Current Account Cost](https://finwire.pl/rankingi/konta-osobiste) | [`finwire_account_cost_index.csv`](indices/finwire_account_cost_index.csv) | PLN | month | 2026-11 - 2026-12 |
| [Finwire Depocast - new deposit rate forecast](https://finwire.pl/indeksy/prognoza-oprocentowania-lokat) | [`finwire_deposit_rate_forecast.csv`](indices/finwire_deposit_rate_forecast.csv) | % | month | 2021-11 - 2026-11 |
| [finwire Deposit Choice Premium](https://finwire.pl/indeksy/lokaty) | [`finwire_deposit_choice_premium.csv`](indices/finwire_deposit_choice_premium.csv) | pp | month | 2026-10 - 2026-11 |
| [finwire Deposit Index](https://finwire.pl/indeksy/lokaty) | [`finwire_deposit_rate_index.csv`](indices/finwire_deposit_rate_index.csv) | % | month | 2026-10 - 2027-01 |
| [finwire Deposit Profitability Barometer](https://finwire.pl/barometr-oplacalnosci-lokat) | [`finwire_real_deposit_rate_barometer.csv`](indices/finwire_real_deposit_rate_barometer.csv) | pp | month | 2015-01 - 2026-12 |
| [finwire Fund Flows Index](https://finwire.pl/fundusze-inwestycyjne) | [`finwire_fund_flows_index.csv`](indices/finwire_fund_flows_index.csv) | % | month | 2020-04 - 2026-11 |
| [finwire Household Inflation](https://finwire.pl/indeksy/inflacja-gospodarstw-domowych) | [`finwire_household_inflation_index.csv`](indices/finwire_household_inflation_index.csv) | % | month | 2018-01 - 2026-11 |
| [finwire OFE vs ZUS Subaccount Gap](https://finwire.pl/ofe) | [`finwire_ofe_vs_subaccount_10y.csv`](indices/finwire_ofe_vs_subaccount_10y.csv) | pp | half-year | 2022-09 - 2026-09 |
| [finwire Penalty Counter](https://finwire.pl/indeksy) | [`finwire_bank_penalty_count.csv`](indices/finwire_bank_penalty_count.csv) | penalties | month | 2026-10 - 2026-12 |
| [finwire Pension Forecast](https://finwire.pl/prognoza-emerytury) | [`finwire_pension_forecast.csv`](indices/finwire_pension_forecast.csv) | % | year | 2026 - 2056 |
| [finwire Pension to Wage](https://finwire.pl/przecietna-emerytura) | [`finwire_pension_wage_ratio.csv`](indices/finwire_pension_wage_ratio.csv) | % | month | 2023-12 - 2026-11 |
| [finwire Polish Pension vs OECD](https://finwire.pl/prognoza-emerytury) | [`finwire_oecd_pension_gap.csv`](indices/finwire_oecd_pension_gap.csv) | pp | year | 2024 - 2024 |
| [finwire Real Average Deposit Rate](https://finwire.pl/indeksy/lokaty) | [`finwire_real_avg_deposit_rate.csv`](indices/finwire_real_avg_deposit_rate.csv) | pp | year | 2005 - 2025 |
| [finwire Real Care Benefit](https://finwire.pl/zasilek-pielegnacyjny) | [`finwire_care_benefit_real.csv`](indices/finwire_care_benefit_real.csv) | PLN | month | 2019-11 - 2026-12 |
| [finwire Real Family Allowance](https://finwire.pl/swiadczenia-rodzinne) | [`finwire_family_allowance_real.csv`](indices/finwire_family_allowance_real.csv) | PLN | month | 2024-11 - 2026-12 |
| [finwire Savings Account Index](https://finwire.pl/indeksy/konta-oszczednosciowe) | [`finwire_savings_rate_index.csv`](indices/finwire_savings_rate_index.csv) | % | month | 2026-11 - 2027-01 |
| [finwire Savings Bond Counter](https://finwire.pl/obligacje-skarbowe) | [`finwire_savings_bond_sales.csv`](indices/finwire_savings_bond_sales.csv) | PLN bn | month | 2015-12 - 2026-11 |
| [finwire Treasury Bond Premium](https://finwire.pl/indeksy/premia-obligacji-skarbowych) | [`finwire_retail_bond_premium.csv`](indices/finwire_retail_bond_premium.csv) | pp | month | 2026-10 - 2026-12 |
| [finwire Working Savings Share](https://finwire.pl/oszczednosci-polakow) | [`finwire_household_invested_share.csv`](indices/finwire_household_invested_share.csv) | % of assets | quarter | 2003-Q4 - 2026-Q2 |
| [finwire Zloty Purchasing Power Barometer](https://finwire.pl/barometr-sily-nabywczej-zlotowki) | [`finwire_purchasing_power_barometer.csv`](indices/finwire_purchasing_power_barometer.csv) | PLN | month | 2020-12 - 2026-12 |
| [finwire ZUS Child Benefit Payouts](https://finwire.pl/800-plus) | [`finwire_child_benefits_payout.csv`](indices/finwire_child_benefits_payout.csv) | PLN bn | month | 2025-01 - 2026-11 |

### Housing

| Index | File | Unit | Period | History |
|---|---|---|---|---|
| [finwire Bailiff Flat Auction Index](https://finwire.pl/okazje-nieruchomosci/licytacje) | [`finwire_bailiff_sale_to_deeds.csv`](indices/finwire_bailiff_sale_to_deeds.csv) | % | month | 2023-12 - 2026-07 |
| [finwire Building Permits Index](https://finwire.pl/pozwolenia-na-budowe) | [`finwire_housing_permits_index.csv`](indices/finwire_housing_permits_index.csv) | decisions (12 months) | month | 2017-12 - 2026-12 |
| [finwire City Cost of Living](https://finwire.pl/koszty-zycia) | [`finwire_city_cost_of_living.csv`](indices/finwire_city_cost_of_living.csv) | PLN per month | month | 2026-11 - 2026-12 |
| [finwire Clean Air Payout Rate](https://finwire.pl/czyste-powietrze) | [`finwire_clean_air_payout_rate.csv`](indices/finwire_clean_air_payout_rate.csv) | % | week | 2024-02-09 - 2026-12-25 |
| [finwire Coal Price](https://finwire.pl/cena-wegla) | [`finwire_coal_price_pl.csv`](indices/finwire_coal_price_pl.csv) | PLN/t | year | 2020 - 2025 |
| [finwire Entry Threshold](https://finwire.pl/prog-wejscia) | [`finwire_entry_threshold_index.csv`](indices/finwire_entry_threshold_index.csv) | % | day | 2026-09-19 - 2027-01-01 |
| [finwire Flats Within the No-Deposit Loan Limit](https://finwire.pl/kredyt-bez-wkladu-wlasnego) | [`finwire_rkm_offer_fit.csv`](indices/finwire_rkm_offer_fit.csv) | % | day | 2026-11-12 - 2026-12-31 |
| [finwire Gas Price Regional Spread](https://finwire.pl/ceny-gazu) | [`finwire_gas_region_spread.csv`](indices/finwire_gas_region_spread.csv) | PLN/kWh | year | 2020 - 2025 |
| [finwire Heat Price](https://finwire.pl/indeksy/cena-ciepla) | [`finwire_heat_price.csv`](indices/finwire_heat_price.csv) | PLN/kWh | day | 2026-12-09 - 2026-12-31 |
| [finwire Heating Season Cold Index](https://finwire.pl/sezon-grzewczy) | [`finwire_heating_season_index.csv`](indices/finwire_heating_season_index.csv) | index | day | 2026-09-16 - 2026-12-30 |
| [finwire Heating Season Cost](https://finwire.pl/sezon-grzewczy) | [`finwire_heating_season_cost.csv`](indices/finwire_heating_season_cost.csv) | PLN per season | day | 2026-11-06 - 2026-11-23 |
| [finwire Homeowners with a Mortgage](https://finwire.pl/ceny-mieszkan/europa) | [`finwire_eu_mortgaged_owners.csv`](indices/finwire_eu_mortgaged_owners.csv) | % of owners | year | 2010 - 2025 |
| [finwire House Building Cost](https://finwire.pl/koszt-budowy-domu) | [`finwire_house_build_cost.csv`](indices/finwire_house_build_cost.csv) | PLN | quarter | 2023-Q1 - 2026-Q4 |
| [Finwire Housecast](https://finwire.pl/prognoza-cen-mieszkan) | [`finwire_housing_valuation_gap.csv`](indices/finwire_housing_valuation_gap.csv) | % | quarter | 2014-Q4 - 2026-Q2 |
| [finwire Household Fixed Costs](https://finwire.pl/indeksy/sztywne-koszty-gospodarstwa) | [`finwire_fixed_cost_burden.csv`](indices/finwire_fixed_cost_burden.csv) | % | month | 2026-01 - 2026-12 |
| [finwire Housing Affordability Barometer](https://finwire.pl/barometr-dostepnosci-mieszkania) | [`finwire_housing_affordability_barometer.csv`](indices/finwire_housing_affordability_barometer.csv) | m² | month | 2023-12 - 2026-12 |
| [finwire Housing Carry](https://finwire.pl/indeksy/carry-nieruchomosci) | [`finwire_housing_carry.csv`](indices/finwire_housing_carry.csv) | pp | month | 2026-11 - 2026-12 |
| [finwire Housing Demographic Pressure](https://finwire.pl/indeksy/presja-demograficzna) | [`finwire_housing_pressure.csv`](indices/finwire_housing_pressure.csv) | persons per dwelling | year | 2012 - 2025 |
| [finwire Location Premium](https://finwire.pl/ceny-mieszkan/warszawa#premia-za-okolice) | [`finwire_location_premium.csv`](indices/finwire_location_premium.csv) | % | quarter | 2026-Q2 - 2026-Q3 |
| [finwire Municipal Fiscal Squeeze](https://finwire.pl/najbogatsze-gminy#nozyce-fiskalne) | [`finwire_local_tax_squeeze.csv`](indices/finwire_local_tax_squeeze.csv) | % | year | 2025 - 2026 |
| [finwire Parking Space Price Index](https://finwire.pl/ceny-miejsc-postojowych) | [`finwire_dev_parking_price.csv`](indices/finwire_dev_parking_price.csv) | PLN | week | 2026-09-21 - 2026-12-28 |
| [finwire Price Gap Index](https://finwire.pl/indeksy/luka-cenowa) | [`finwire_price_gap_index.csv`](indices/finwire_price_gap_index.csv) | % | quarter | 2025-Q4 - 2026-Q3 |
| [finwire Public Flat Tender Index](https://finwire.pl/okazje-nieruchomosci/przetargi) | [`finwire_public_tender_to_deeds.csv`](indices/finwire_public_tender_to_deeds.csv) | % | month | 2013-02 - 2026-11 |
| [finwire Residential Property Tax Cap](https://finwire.pl/kalkulatory/podatek-od-nieruchomosci#przyszly-rok) | [`finwire_property_tax_cap.csv`](indices/finwire_property_tax_cap.csv) | PLN/m² | year | 2026-01 - 2026-07-28 |
| [finwire Suburban Discount](https://finwire.pl/najtansze-mieszkania-w-polsce#rabat-podmiejski) | [`finwire_suburban_discount.csv`](indices/finwire_suburban_discount.csv) | % | quarter | 2023-Q4 - 2026-Q3 |
| [finwire Tourism Pressure](https://finwire.pl/najem-krotkoterminowy) | [`finwire_tourism_pressure.csv`](indices/finwire_tourism_pressure.csv) | per 1,000 residents | year | 2023 - 2026 |
| [finwire Transaction Price Index](https://finwire.pl/raporty/indeks-cen-transakcyjnych) | [`finwire_rcn_price_index.csv`](indices/finwire_rcn_price_index.csv) | PLN/m² | quarter | 2025-Q4 - 2026-Q3 |
| [finwire Waste Fee](https://finwire.pl/kalkulatory/oplata-za-smieci) | [`finwire_waste_fee_pl.csv`](indices/finwire_waste_fee_pl.csv) | PLN per person per month | year | 2020 - 2025 |

### Market

| Index | File | Unit | Period | History |
|---|---|---|---|---|
| [finwire Average Life Insurance Premium](https://finwire.pl/ubezpieczenie-na-zycie) | [`finwire_life_avg_premium.csv`](indices/finwire_life_avg_premium.csv) | PLN | quarter | 2018-Q1 - 2026-Q3 |
| [finwire Average Motor TPL Premium](https://finwire.pl/ubezpieczenia/srednia-cena-oc) | [`finwire_oc_avg_premium.csv`](indices/finwire_oc_avg_premium.csv) | PLN | quarter | 2017-Q4 - 2026-Q3 |
| [finwire Brent Oil in PLN](https://finwire.pl/cena-ropy) | [`finwire_brent_pln.csv`](indices/finwire_brent_pln.csv) | PLN per barrel | day | 1995-01-31 - 2026-12-29 |
| [finwire Car Registrations Pulse](https://finwire.pl/rejestracje-samochodow) | [`finwire_car_registrations_pulse.csv`](indices/finwire_car_registrations_pulse.csv) | % | month | 2015-12 - 2026-10 |
| [finwire Charger Density](https://finwire.pl/samochody-elektryczne) | [`finwire_ev_charging_coverage.csv`](indices/finwire_ev_charging_coverage.csv) | per 1,000 BEV and PHEV cars | month | 2019-12 - 2026-12 |
| [finwire Charger Growth](https://finwire.pl/mapa-ladowarek) | [`finwire_ev_infrastructure_growth.csv`](indices/finwire_ev_infrastructure_growth.csv) | % | month | 2020-12 - 2026-12 |
| [finwire Charger Occupancy](https://finwire.pl/oblozenie-ladowarek) | [`finwire_ev_charger_occupancy.csv`](indices/finwire_ev_charger_occupancy.csv) | % | week | 2026-11-09 - 2026-12-21 |
| [finwire Charger Reliability](https://finwire.pl/rankingi/sieci-ladowania) | [`finwire_ev_charger_reliability.csv`](indices/finwire_ev_charger_reliability.csv) | % | day | 2026-11-06 - 2026-12-31 |
| [finwire Charging Price Index](https://finwire.pl/ceny-ladowania) | [`finwire_ev_charging_price_index.csv`](indices/finwire_ev_charging_price_index.csv) | PLN/kWh | month | 2026-11 - 2027-01 |
| [finwire Chinese Brands Share](https://finwire.pl/rejestracje-samochodow) | [`finwire_chinese_brands_share.csv`](indices/finwire_chinese_brands_share.csv) | % | month | 2023-01 - 2026-11 |
| [finwire Cost of 100 km](https://finwire.pl/koszt-auta) | [`finwire_car_cost_100km.csv`](indices/finwire_car_cost_100km.csv) | PLN/100 km | day | 2025-11-05 - 2027-01-01 |
| [finwire Crude Oil in the Petrol Price](https://finwire.pl/cena-ropy) | [`finwire_crude_share_pb95.csv`](indices/finwire_crude_share_pb95.csv) | % of the price per litre | week | 2005-01-03 - 2026-12-28 |
| [finwire Daily Price Index](https://finwire.pl/dzienny-indeks-cen) | [`finwire_daily_price_index.csv`](indices/finwire_daily_price_index.csv) | index | day | 2026-11-13 - 2026-12-31 |
| [finwire Debt per Person](https://finwire.pl/dlug-publiczny) | [`finwire_public_debt_per_capita.csv`](indices/finwire_public_debt_per_capita.csv) | PLN | month | 2011-01 - 2026-10 |
| [finwire EU Catch-Up Counter](https://finwire.pl/pkb-per-capita) | [`finwire_eu_convergence_years.csv`](indices/finwire_eu_convergence_years.csv) | years | year | 2005 - 2025 |
| [finwire Euro Year Position](https://finwire.pl/prognoza-kursu-euro) | [`finwire_eur_12m_percentile.csv`](indices/finwire_eur_12m_percentile.csv) | % | day | 2002-02-27 - 2026-12-31 |
| [finwire EV Share of New Cars](https://finwire.pl/samochody-elektryczne) | [`finwire_ev_share_new_cars.csv`](indices/finwire_ev_share_new_cars.csv) | % | year | 2013 - 2025 |
| [finwire Excise Share in Cigarette Prices](https://finwire.pl/ceny-w-sklepach) | [`finwire_cigarette_excise_share.csv`](indices/finwire_cigarette_excise_share.csv) | % | year | 2026 - 2027 |
| [finwire Farm Profitability Index](https://finwire.pl/oplacalnosc-rolnictwa) | [`finwire_agri_profitability.csv`](indices/finwire_agri_profitability.csv) | pts (100 = 10-year average) | month | 2015-01 - 2026-11 |
| [finwire Forecast Accuracy](https://finwire.pl/prognozy-dla-polski#trafnosc) | [`finwire_forecast_accuracy.csv`](indices/finwire_forecast_accuracy.csv) | pp | year | 2012 - 2025 |
| [Finwire Fuelcast: 95 petrol in 3 months](https://finwire.pl/prognoza-cen-paliw) | [`finwire_fuelcast_pb95_3m.csv`](indices/finwire_fuelcast_pb95_3m.csv) | PLN/l | day | 2026-11-29 - 2026-12-31 |
| [Finwire Fuelcast: diesel in 3 months](https://finwire.pl/prognoza-cen-paliw) | [`finwire_fuelcast_diesel_3m.csv`](indices/finwire_fuelcast_diesel_3m.csv) | PLN/l | day | 2026-11-29 - 2026-12-31 |
| [Finwire Fuelcast: LPG in 3 months](https://finwire.pl/prognoza-cen-paliw) | [`finwire_fuelcast_lpg_3m.csv`](indices/finwire_fuelcast_lpg_3m.csv) | PLN/l | day | 2026-11-29 - 2026-12-31 |
| [Finwire FXcast: Czech koruna range in 3 months](https://finwire.pl/prognoza-kursu-korony-czeskiej) | [`finwire_fxcast_czk_3m.csv`](indices/finwire_fxcast_czk_3m.csv) | % | day | 2026-11-24 - 2026-12-31 |
| [Finwire FXcast: dollar range in 3 months](https://finwire.pl/prognoza-kursu-dolara) | [`finwire_fxcast_usd_3m.csv`](indices/finwire_fxcast_usd_3m.csv) | % | day | 2026-11-24 - 2026-12-31 |
| [Finwire FXcast: euro range in 3 months](https://finwire.pl/prognoza-kursu-euro) | [`finwire_fxcast_eur_3m.csv`](indices/finwire_fxcast_eur_3m.csv) | % | day | 2026-11-24 - 2026-12-31 |
| [Finwire FXcast: franc range in 3 months](https://finwire.pl/prognoza-kursu-franka) | [`finwire_fxcast_chf_3m.csv`](indices/finwire_fxcast_chf_3m.csv) | % | day | 2026-11-24 - 2026-12-31 |
| [Finwire FXcast: Hungarian forint range in 3 months](https://finwire.pl/prognoza-kursu-forinta) | [`finwire_fxcast_huf_3m.csv`](indices/finwire_fxcast_huf_3m.csv) | % | day | 2026-11-24 - 2026-12-31 |
| [Finwire FXcast: Japanese yen range in 3 months](https://finwire.pl/prognoza-kursu-jena) | [`finwire_fxcast_jpy_3m.csv`](indices/finwire_fxcast_jpy_3m.csv) | % | day | 2026-11-24 - 2026-12-31 |
| [Finwire FXcast: Norwegian krone range in 3 months](https://finwire.pl/prognoza-kursu-korony-norweskiej) | [`finwire_fxcast_nok_3m.csv`](indices/finwire_fxcast_nok_3m.csv) | % | day | 2026-11-24 - 2026-12-31 |
| [Finwire FXcast: pound range in 3 months](https://finwire.pl/prognoza-kursu-funta) | [`finwire_fxcast_gbp_3m.csv`](indices/finwire_fxcast_gbp_3m.csv) | % | day | 2026-11-24 - 2026-12-31 |
| [Finwire FXcast: Swedish krone range in 3 months](https://finwire.pl/prognoza-kursu-korony-szwedzkiej) | [`finwire_fxcast_sek_3m.csv`](indices/finwire_fxcast_sek_3m.csv) | % | day | 2026-11-24 - 2026-12-31 |
| [finwire Gold Average Price Change](https://finwire.pl/zloto) | [`finwire_gold_avg_change.csv`](indices/finwire_gold_avg_change.csv) | % | year | 2014 - 2026 |
| [finwire Gold to Silver Ratio](https://finwire.pl/srebro) | [`finwire_gold_silver_ratio.csv`](indices/finwire_gold_silver_ratio.csv) | ounces of silver per ounce of gold | month | 1995-01 - 2026-11 |
| [Finwire Goldcast: price of 1 g of gold in 3 months](https://finwire.pl/prognoza-ceny-zlota) | [`finwire_goldcast_3m.csv`](indices/finwire_goldcast_3m.csv) | PLN | day | 2026-12-18 - 2026-12-31 |
| [Finwire Hurtcast: 95 petrol](https://finwire.pl/hurtowe-ceny-paliw) | [`finwire_hurtcast_pb95.csv`](indices/finwire_hurtcast_pb95.csv) | PLN/l | day | 2024-12-13 - 2027-01-01 |
| [Finwire Hurtcast: diesel](https://finwire.pl/hurtowe-ceny-paliw) | [`finwire_hurtcast_diesel.csv`](indices/finwire_hurtcast_diesel.csv) | PLN/l | day | 2024-12-13 - 2027-01-01 |
| [finwire Interest Share of Bank Income](https://finwire.pl/bank) | [`finwire_bank_interest_share.csv`](indices/finwire_bank_interest_share.csv) | % | month | 2018-12 - 2026-10 |
| [finwire LPG vs Petrol](https://finwire.pl/ceny-paliw#lpg) | [`finwire_lpg_share_pb95.csv`](indices/finwire_lpg_share_pb95.csv) | % of the Pb95 price per litre | week | 2005-01-03 - 2026-12-28 |
| [finwire Municipal Spending per Resident](https://finwire.pl/budzet-gminy) | [`finwire_gmina_spending_per_capita.csv`](indices/finwire_gmina_spending_per_capita.csv) | PLN per resident | year | 2024 - 2025 |
| [finwire NBP Rate Position](https://finwire.pl/stopy-procentowe) | [`finwire_policy_rate_rank.csv`](indices/finwire_policy_rate_rank.csv) | rank | month | 2000-01 - 2026-12 |
| [finwire New Business Ratio](https://finwire.pl/finanse-firmy) | [`finwire_new_business_ratio.csv`](indices/finwire_new_business_ratio.csv) | per 100 closures | month | 2020-10 - 2026-11 |
| [finwire New Companies Pulse](https://finwire.pl/finanse-firmy) | [`finwire_new_companies_pulse.csv`](indices/finwire_new_companies_pulse.csv) | % y/y | month | 2024-11 - 2026-11 |
| [Finwire Nowcast](https://finwire.pl/nowcast) | [`finwire_nowcast.csv`](indices/finwire_nowcast.csv) | % | month | 2022-12 - 2027-01 |
| [finwire Offer Change Ticker](https://finwire.pl/zmiany-ofert) | [`finwire_offer_ticker.csv`](indices/finwire_offer_ticker.csv) | count | day | 2026-09-11 - 2026-12-31 |
| [finwire PIT per Resident](https://finwire.pl/najbogatsze-gminy#podatek-pit) | [`finwire_pit_per_capita.csv`](indices/finwire_pit_per_capita.csv) | PLN | year | 2022 - 2025 |
| [finwire Poland Debt vs 60% of GDP](https://finwire.pl/dlug-publiczny/europa) | [`finwire_eu_debt_threshold_gap.csv`](indices/finwire_eu_debt_threshold_gap.csv) | pp | quarter | 2010-Q1 - 2026-Q2 |
| [finwire Poland Rating](https://finwire.pl/dlug-publiczny) | [`finwire_poland_rating.csv`](indices/finwire_poland_rating.csv) | notches | year | 1995 - 2027 |
| [finwire Poland-EU Fuel Price Gap](https://finwire.pl/ceny-paliw-w-europie) | [`finwire_eu_fuel_price_gap.csv`](indices/finwire_eu_fuel_price_gap.csv) | % of EU average | week | 2010-01-18 - 2026-12-28 |
| [finwire Poland-EU Inflation Gap](https://finwire.pl/inflacja-w-europie) | [`finwire_eu_inflation_gap.csv`](indices/finwire_eu_inflation_gap.csv) | pp | month | 2000-12 - 2026-11 |
| [finwire Poland-EU Power Price Gap](https://finwire.pl/ceny-pradu-w-europie) | [`finwire_eu_power_price_gap.csv`](indices/finwire_eu_power_price_gap.csv) | % of EU average | half-year | 2017-S1 - 2026-S1 |
| [finwire Poland-Germany Borrowing Cost Gap](https://finwire.pl/rentownosci-obligacji#roznica-polska-niemcy) | [`finwire_pl_de_yield_spread.csv`](indices/finwire_pl_de_yield_spread.csv) | pp | month | 2001-01 - 2026-11 |
| [finwire Polish Household Income vs EU](https://finwire.pl/zarobki/europa) | [`finwire_eu_household_income_gap.csv`](indices/finwire_eu_household_income_gap.csv) | % of EU | year | 2011 - 2025 |
| [finwire Polish Tax Wedge vs OECD](https://finwire.pl/zarobki/europa) | [`finwire_oecd_tax_wedge_gap.csv`](indices/finwire_oecd_tax_wedge_gap.csv) | pp | year | 2000 - 2025 |
| [finwire Polish Wage vs EU Average](https://finwire.pl/zarobki/europa) | [`finwire_eu_net_wage_gap.csv`](indices/finwire_eu_net_wage_gap.csv) | % of EU average | year | 2013 - 2025 |
| [finwire Power Price Index](https://finwire.pl/ceny-pradu-jutro) | [`finwire_power_price_index.csv`](indices/finwire_power_price_index.csv) | PLN/MWh | day | 2024-07-01 - 2027-01-01 |
| [finwire Prosumer Gap](https://finwire.pl/rcem) | [`finwire_prosumer_gap.csv`](indices/finwire_prosumer_gap.csv) | % of the grid price per kWh | month | 2022-06 - 2026-11 |
| [finwire Quarters Without Recession](https://finwire.pl/pkb) | [`finwire_quarters_without_recession.csv`](indices/finwire_quarters_without_recession.csv) | quarters | quarter | 2001-Q2 - 2026-Q3 |
| [finwire Shopping Basket](https://finwire.pl/ceny-w-sklepach) | [`finwire_shopping_basket_index.csv`](indices/finwire_shopping_basket_index.csv) | PLN | month | 2018-01 - 2026-11 |
| [finwire Teacher Pay to Median Wage](https://finwire.pl/kalkulatory/zarobki-nauczyciel) | [`finwire_teacher_median_ratio.csv`](indices/finwire_teacher_median_ratio.csv) | % of median | month | 2026-01 - 2026-06 |
| [finwire Ultra-Fast Charger Coverage](https://finwire.pl/szybkie-ladowarki) | [`finwire_ev_fast_coverage.csv`](indices/finwire_ev_fast_coverage.csv) | % | day | 2026-12-10 - 2026-12-31 |
| [finwire US Debt Counter](https://finwire.pl/gospodarka-usa) | [`finwire_us_debt_per_second.csv`](indices/finwire_us_debt_per_second.csv) | USD/s | day | 2011-01-31 - 2026-12-29 |
| [finwire US Real Wages](https://finwire.pl/gospodarka-usa) | [`finwire_us_real_wage_growth.csv`](indices/finwire_us_real_wage_growth.csv) | pp | month | 2011-01 - 2026-11 |
| [finwire Youth Unemployment Multiplier](https://finwire.pl/bezrobocie-w-europie) | [`finwire_eu_youth_unemployment_ratio.csv`](indices/finwire_eu_youth_unemployment_ratio.csv) | times | month | 2010-01 - 2026-10 |
| [Finwire Zlomcast: copper scrap import price](https://finwire.pl/cena-zlomu) | [`finwire_zlomcast_copper.csv`](indices/finwire_zlomcast_copper.csv) | PLN | month | 2026-10 - 2027-01 |

### Law

| Index | File | Unit | Period | History |
|---|---|---|---|---|
| [finwire Family Week Resort Fee](https://finwire.pl/oplaty-lokalne#oplata-miejscowa) | [`finwire_resort_fee_family_week.csv`](indices/finwire_resort_fee_family_week.csv) | PLN | year | 2027 - 2027 |
| [finwire Health Contribution Forecast](https://finwire.pl/ubezpieczenie-zdrowotne) | [`finwire_health_contribution_forecast.csv`](indices/finwire_health_contribution_forecast.csv) | PLN | quarter | 2020-Q3 - 2027-Q1 |
| [finwire KNF Warnings Monitor](https://finwire.pl/ostrzezenia-knf) | [`finwire_knf_warnings_monitor.csv`](indices/finwire_knf_warnings_monitor.csv) | entries | week | 2026-11-09 - 2026-12-21 |
| [finwire Next Year Limits](https://finwire.pl/indeksy/limity-na-przyszly-rok) | [`finwire_next_year_limits.csv`](indices/finwire_next_year_limits.csv) | % | day | 2026-06-30 - 2026-12-31 |
| [finwire Personal Finance Calendar](https://finwire.pl/kalendarz-zmian) | [`finwire_legal_calendar.csv`](indices/finwire_legal_calendar.csv) | count | day | 2026-11-01 - 2027-01-01 |
| [finwire Rulings for Borrowers](https://finwire.pl/wyroki-kredytowe) | [`finwire_borrower_win_share.csv`](indices/finwire_borrower_win_share.csv) | % | month | 2023-12 - 2026-12 |
| [finwire Tax Rulings Pulse](https://finwire.pl/rozliczenie-pit) | [`finwire_tax_rulings_pulse.csv`](indices/finwire_tax_rulings_pulse.csv) | rulings | week | 2025-12-08 - 2026-12-21 |
| [finwire Top PIT Bracket Multiplier](https://finwire.pl/rozliczenie-pit#pit-w-liczbach) | [`finwire_pit_top_bracket_multiplier.csv`](indices/finwire_pit_top_bracket_multiplier.csv) | times | year | 2019 - 2024 |

### Health

| Index | File | Unit | Period | History |
|---|---|---|---|---|
| [finwire Access to Care Index](https://finwire.pl/kolejki-do-lekarzy) | [`finwire_care_access_index.csv`](indices/finwire_care_access_index.csv) | days | month | 2026-11 - 2026-12 |

---

## Forecasts and estimates

Indices that are a forecast or a model estimate (`kind` = `forecast` in `indices.csv`):

- [Finwire Bondcast - savings bond rate in the next period](https://finwire.pl/obligacje-skarbowe/oprocentowanie-w-kolejnym-okresie) - [`indices/finwire_bond_next_rate.csv`](indices/finwire_bond_next_rate.csv)
- [Finwire Depocast - new deposit rate forecast](https://finwire.pl/indeksy/prognoza-oprocentowania-lokat) - [`indices/finwire_deposit_rate_forecast.csv`](indices/finwire_deposit_rate_forecast.csv)
- [Finwire Fuelcast: 95 petrol in 3 months](https://finwire.pl/prognoza-cen-paliw) - [`indices/finwire_fuelcast_pb95_3m.csv`](indices/finwire_fuelcast_pb95_3m.csv)
- [Finwire Fuelcast: diesel in 3 months](https://finwire.pl/prognoza-cen-paliw) - [`indices/finwire_fuelcast_diesel_3m.csv`](indices/finwire_fuelcast_diesel_3m.csv)
- [Finwire Fuelcast: LPG in 3 months](https://finwire.pl/prognoza-cen-paliw) - [`indices/finwire_fuelcast_lpg_3m.csv`](indices/finwire_fuelcast_lpg_3m.csv)
- [Finwire FXcast: Czech koruna range in 3 months](https://finwire.pl/prognoza-kursu-korony-czeskiej) - [`indices/finwire_fxcast_czk_3m.csv`](indices/finwire_fxcast_czk_3m.csv)
- [Finwire FXcast: dollar range in 3 months](https://finwire.pl/prognoza-kursu-dolara) - [`indices/finwire_fxcast_usd_3m.csv`](indices/finwire_fxcast_usd_3m.csv)
- [Finwire FXcast: euro range in 3 months](https://finwire.pl/prognoza-kursu-euro) - [`indices/finwire_fxcast_eur_3m.csv`](indices/finwire_fxcast_eur_3m.csv)
- [Finwire FXcast: franc range in 3 months](https://finwire.pl/prognoza-kursu-franka) - [`indices/finwire_fxcast_chf_3m.csv`](indices/finwire_fxcast_chf_3m.csv)
- [Finwire FXcast: Hungarian forint range in 3 months](https://finwire.pl/prognoza-kursu-forinta) - [`indices/finwire_fxcast_huf_3m.csv`](indices/finwire_fxcast_huf_3m.csv)
- [Finwire FXcast: Japanese yen range in 3 months](https://finwire.pl/prognoza-kursu-jena) - [`indices/finwire_fxcast_jpy_3m.csv`](indices/finwire_fxcast_jpy_3m.csv)
- [Finwire FXcast: Norwegian krone range in 3 months](https://finwire.pl/prognoza-kursu-korony-norweskiej) - [`indices/finwire_fxcast_nok_3m.csv`](indices/finwire_fxcast_nok_3m.csv)
- [Finwire FXcast: pound range in 3 months](https://finwire.pl/prognoza-kursu-funta) - [`indices/finwire_fxcast_gbp_3m.csv`](indices/finwire_fxcast_gbp_3m.csv)
- [Finwire FXcast: Swedish krone range in 3 months](https://finwire.pl/prognoza-kursu-korony-szwedzkiej) - [`indices/finwire_fxcast_sek_3m.csv`](indices/finwire_fxcast_sek_3m.csv)
- [Finwire Goldcast: price of 1 g of gold in 3 months](https://finwire.pl/prognoza-ceny-zlota) - [`indices/finwire_goldcast_3m.csv`](indices/finwire_goldcast_3m.csv)
- [finwire Health Contribution Forecast](https://finwire.pl/ubezpieczenie-zdrowotne) - [`indices/finwire_health_contribution_forecast.csv`](indices/finwire_health_contribution_forecast.csv)
- [Finwire Housecast](https://finwire.pl/prognoza-cen-mieszkan) - [`indices/finwire_housing_valuation_gap.csv`](indices/finwire_housing_valuation_gap.csv)
- [Finwire Hurtcast: 95 petrol](https://finwire.pl/hurtowe-ceny-paliw) - [`indices/finwire_hurtcast_pb95.csv`](indices/finwire_hurtcast_pb95.csv)
- [Finwire Hurtcast: diesel](https://finwire.pl/hurtowe-ceny-paliw) - [`indices/finwire_hurtcast_diesel.csv`](indices/finwire_hurtcast_diesel.csv)
- [finwire Leading Credit Stress](https://finwire.pl/mapa-stresu-kredytowego#kredyty-zagrozone) - [`indices/finwire_npl_forecast.csv`](indices/finwire_npl_forecast.csv)
- [finwire Next Year Limits](https://finwire.pl/indeksy/limity-na-przyszly-rok) - [`indices/finwire_next_year_limits.csv`](indices/finwire_next_year_limits.csv)
- [Finwire Nowcast](https://finwire.pl/nowcast) - [`indices/finwire_nowcast.csv`](indices/finwire_nowcast.csv)
- [finwire Pension Forecast](https://finwire.pl/prognoza-emerytury) - [`indices/finwire_pension_forecast.csv`](indices/finwire_pension_forecast.csv)
- [Finwire Zlomcast: copper scrap import price](https://finwire.pl/cena-zlomu) - [`indices/finwire_zlomcast_copper.csv`](indices/finwire_zlomcast_copper.csv)

Next-year limits: an estimate of each item from the statutory formula before the official act, then the official figure. The path file shows how the estimate changed with new data; the accuracy file compares past estimates with the official figures.

- [Pension indexation rate](https://finwire.pl/waloryzacja-emerytur) (`pension_indexation`)
- [Minimum pension](https://finwire.pl/waloryzacja-emerytur) (`min_pension`)
- [Minimum wage](https://finwire.pl/placa-minimalna) (`min_wage`)
- [Minimum hourly rate](https://finwire.pl/placa-minimalna) (`min_hourly`)
- [Preferential ZUS contribution base](https://finwire.pl/kalkulatory/skladki-zus) (`zus_preferential_base`)
- [Projected average wage](https://finwire.pl/stawki-i-limity) (`prognosed_wage`)
- [IKE contribution limit](https://finwire.pl/kalkulatory/ike-ikze) (`ike`)
- [IKZE contribution limit](https://finwire.pl/kalkulatory/ike-ikze) (`ikze`)
- [IKZE contribution limit for the self-employed](https://finwire.pl/kalkulatory/ike-ikze) (`ikze_self_employed`)
- [Annual cap on the ZUS pension contribution base (30x)](https://finwire.pl/kalkulatory/skladki-zus) (`pension_base_cap_30x`)
- [Standard ZUS contribution base for business owners](https://finwire.pl/kalkulatory/skladki-zus) (`zus_full_base`)
- [Revenue limit for the lump-sum tax](https://finwire.pl/kalkulatory/ryczalt-ewidencjonowany) (`ryczalt_limit`)
- [CIT small taxpayer limit](https://finwire.pl/kalkulatory/jdg-czy-spolka) (`cit_small_taxpayer`)
- [VAT small taxpayer limit](https://finwire.pl/stawki-i-limity) (`vat_small_taxpayer`)
- [PIT small taxpayer limit](https://finwire.pl/kalkulatory/forma-opodatkowania) (`pit_small_taxpayer`)
- [One-off de minimis depreciation limit](https://finwire.pl/stawki-i-limity) (`depreciation_de_minimis`)
- [Full accounting threshold](https://finwire.pl/kalkulatory/forma-opodatkowania) (`full_accounting_threshold`)
- [Petty fiscal offence threshold](https://finwire.pl/stawki-i-limity) (`kks_offence_threshold`)

---

## Data via API

The same indices with the latest reading: [finwire.pl public API](https://public-api.finwire.pl) (`/v1/finwire-index/{id}`), no key, JSON with source and citation. MCP server for AI assistants and the OpenAPI specification: [finwire-pl/api](https://github.com/finwire-pl/api).

---

## License

Data in this repository: [CC BY 4.0](LICENSE) (finwire.pl). Indices are computed by finwire.pl; the input sources of each index are listed in the `sources` column of `indices.csv`. Informational data only, not investment, tax or legal advice.

Built by [finwire.pl](https://finwire.pl) - Polish personal finance tools and data. All indices: [finwire.pl/indeksy](https://finwire.pl/indeksy).
