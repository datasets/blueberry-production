# Provenance

`blueberries.csv.gz` (sha256 a308d6a79dcb3a3acf1b0f8d7018eddcad45b297f8963aad0b8e98a02b129a60): every blueberry row, unchanged, from FAO's bulk file "Crops and livestock products", https://bulks-faostat.fao.org/production/Production_Crops_Livestock_E_All_Data_(Normalized).zip (34 MB, not kept). The data file inside is dated 23 December 2025; FAO's catalogue gives 31 December 2025 as its last update. Retrieved 27 December 2026 with User-Agent `DataHub (+https://datahub.io)`. It is a snapshot; the scheduled job updates `data/` only.

Licence (https://www.fao.org/contact-us/terms/db-terms-of-use/en): "Unless specified otherwise in their metadata or webpage, all datasets disseminated through FAO corporate statistical databases (see examples in Annex 1) are licensed under the Creative Commons Attribution-4.0 International licence (CC BY 4.0)", with further terms: no suggestion of FAO's endorsement, and no use to promote a commercial enterprise or its products.

Changes made: blueberry rows only; figures side by side in one row per country and year; yield turned from kilograms into tonnes per hectare; rounded to whole tonnes; ; world regions and country groups left out; years with neither a harvest nor a land figure left out.
