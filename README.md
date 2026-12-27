Peru grew almost no blueberries in 2010. In 2024 it harvested 350,000 tonnes, nearly as many as the United States. This dataset shows how many blueberries each country grew, and on how much land, by year since 1961.

## What stands out

- **Peru came from nowhere.** Its harvest passed 1,000 tonnes in 2013, 100,000 in 2019 and 350,000 in 2024. It overtook Canada in 2020.
- **The United States is still ahead.** It harvested 400,000 tonnes in 2024, twice as many as in 2010.
- **Chile, once the big southern grower, has slipped.** By FAO's estimates its harvest peaked at 130,000 tonnes in 2019 and was 97,000 in 2024.
- **Mexico has grown fast too:** 81,000 tonnes in 2024, against about 1,000 in 2010.
- **Peru gets much more from its land.** It harvested 12.6 tonnes a hectare in 2024, against 8 in the United States and 3.6 in Canada.

## Data

- `data/countries.csv`: one row per country and year, with the harvest in tonnes, the land in hectares and the yield.
- `data/world.csv`: the same for all countries FAO has figures for.

## Caveats

- **China is missing.** FAO, the UN's food and agriculture agency, has no blueberry figures for it, though China grows them. So the world totals are too low, and we give no country's share of the world.
- **Not every figure is official.** For 2024, 7 of the 35 countries with a harvest have figures that are estimates or worked out by FAO, Chile's and Morocco's among them. Check the status columns before quoting one.
- **Many countries start later than 1961,** Peru in 2010 and Chile in 1991 for example. A 0 means the country reported none.
- **Harvests per hectare are rough.** Some countries report all the land planted, not only the land harvested, so treat harvests per hectare as rough. FAO's [method note](https://files-faostat.fao.org/production/QCL/QCL_methodology_e.pdf) also says its fruit figures mostly cover orchards grown for sale.
- **The file runs to 2024.** FAO publishes each year's figures about a year later.

## Source and licence

FAO. 2025. [FAOSTAT: Crops and livestock products](https://www.fao.org/faostat/en/#data/QCL). Accessed on 27 December 2026. Licence: CC-BY-4.0. FAO's [database terms](https://www.fao.org/contact-us/terms/db-terms-of-use/en/) add that the data must not be used to suggest FAO's endorsement or to promote a company or its products. We kept the blueberry rows and put the figures side by side; FAO does not endorse this copy.

See also [avocado production by country](https://datahub.io/core/avocado-production) and [crop yields by country](https://datahub.io/core/crop-yields).

## Upkeep

Updated annually: a job looks for FAO's new file five times a year and checks that the countries add up to FAO's total. Figures quoted here and in the chart text are for 2024.
