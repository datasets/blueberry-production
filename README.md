Peru grew almost no blueberries in 2010. In 2024 it harvested 350,000 tonnes, nearly as many as the United States. This dataset shows how many blueberries each country grew, and on how much land, by year since 1961.

## What stands out

- **Peru came from nowhere.** Its harvest passed 1,000 tonnes in 2013, 100,000 in 2019 and 350,000 in 2024. It overtook Canada in 2020. The climb was not smooth: the harvest fell by a fifth in 2023.
- **The United States still grows more than Peru.** It harvested 400,000 tonnes in 2024, twice as many as in 2010.
- **Chile, once the big southern grower, has slipped.** By FAO's estimates its harvest peaked at 130,000 tonnes in 2019 and was 97,000 in 2024.
- **Mexico has grown fast too:** 81,000 tonnes in 2024, against about 1,000 in 2010.

## Data

- `data/countries.csv`: one row per country and year, with the harvest in tonnes, the land in hectares and the yield.
- `data/world.csv`: the same for all countries FAO has figures for.

## Caveats

- **China is missing, and it is probably the biggest grower.** FAO, the UN's food and agriculture agency, has no blueberry figures for it. China Daily put its 2024 harvest at [about 780,000 tonnes](https://www.chinadaily.com.cn/a/202503/05/WS67c7a65ea310c240449d8ac2.html), about twice that of the United States. So the world totals here are far too low, and we give no country's share of the world.
- **Not every figure is official.** For 2024, 7 of the 35 countries with a harvest have figures that are estimates or worked out by FAO, Chile's and Morocco's among them. Check the status columns before quoting one.
- **Many countries start later than 1961,** Peru in 2010 and Chile in 1991 for example. A 0 means the country reported none.
- **Harvests per hectare are rough.** FAO has estimated Peru's land since 2019, using the same harvest per hectare every year since 2020. Some countries report all the land planted, not only the land harvested. FAO's [method note](https://files-faostat.fao.org/production/QCL/QCL_methodology_e.pdf) also says its fruit figures mostly cover orchards grown for sale.
- **The file runs to 2024.** FAO publishes each year's figures about a year later.

## Source and licence

FAO. 2025. [FAOSTAT: Crops and livestock products](https://www.fao.org/faostat/en/#data/QCL). Accessed on 27 December 2026. Licence: CC-BY-4.0. FAO's [database terms](https://www.fao.org/contact-us/terms/db-terms-of-use/en/) add that the data must not be used to suggest FAO's endorsement or to promote a company or its products. We kept the blueberry rows and put the figures side by side; FAO does not endorse this copy.

See also [avocado production by country](https://datahub.io/core/avocado-production) and [crop yields by country](https://datahub.io/core/crop-yields).

## Upkeep

Updated annually: a job looks for FAO's new file five times a year and checks that the countries add up to FAO's total. (In 2019 they fall 1% short in FAO's own file.) Figures quoted here and in the chart text are for 2024.
