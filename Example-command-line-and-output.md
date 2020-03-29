
Command

`
 go run covid19togapminder.go -dir=/c/Corona/COVID-19/csse_covid_19_data/csse_covid_19_time_series/ -out=./example/gapminder.csv
`

Log output

`
Convert Files
  time_series_covid19_confirmed_global.csv
  time_series_covid19_deaths_global.csv
  time_series_covid19_recovered_global.csv
Read population Data File
Create Relative Data
  Ratio: Death/Confirmed
    Line Missing: Yukon-Canada
    Line Missing: Diamond Princess-Canada
    Line Missing: Ontario-Canada
    Line Missing: British Columbia-Canada
    Line Missing: Prince Edward Island-Canada
    Line Missing: Northwest Territories-Canada
    Line Missing: Nova Scotia-Canada
    Line Missing: Saskatchewan-Canada
    Line Missing: Newfoundland and Labrador-Canada
    Line Missing: Grand Princess-Canada
    Line Missing: New Brunswick-Canada
    Line Missing: Manitoba-Canada
    Line Missing: Alberta-Canada
    Line Missing: Recovered-Canada
    Line Missing: Quebec-Canada
  Ratio: Confirmed/Recovered
    Line Missing: Northwest Territories-Canada
    Line Missing: Prince Edward Island-Canada
    Line Missing: Alberta-Canada
    Line Missing: Nova Scotia-Canada
    Line Missing: Grand Princess-Canada
    Line Missing: Recovered-Canada
    Line Missing: New Brunswick-Canada
    Line Missing: Manitoba-Canada
    Line Missing: Quebec-Canada
    Line Missing: Newfoundland and Labrador-Canada
    Line Missing: Saskatchewan-Canada
    Line Missing: Yukon-Canada
    Line Missing: Ontario-Canada
    Line Missing: British Columbia-Canada
    Line Missing: Diamond Princess-Canada
  Ratio: Death/Recovered
Create Daily Data
  Day: Death
  Day: Confirmed
  Day: Recovered
Create Population Normalized Data
  Population Normalized: Death
  Population Normalized: Confirmed
  Population Normalized: Recovered
Write Gapminder Data
  time_series_covid19_confirmed_global.csv
  Day: Confirmed
  Day: Death
  Day: Recovered
  Population Normalized: Confirmed
  Population Normalized: Death
  Population Normalized: Recovered
  Ratio: Confirmed/Recovered
  Ratio: Death/Confirmed
  Ratio: Death/Recovered
  time_series_covid19_deaths_global.csv
  time_series_covid19_recovered_global.csv
`

