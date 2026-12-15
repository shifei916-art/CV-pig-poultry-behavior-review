# Computer Vision-Based Behavior Monitoring in Pig and Poultry Production

These files support the revised manuscript on computer vision-based behavior monitoring in pig and poultry production. The final bibliometric corpus comprises **708 records** published from 2002 to 2025.

## Contents

- **Search strategy.** [Web of Science Core Collection](search_strings/web_of_science_search_string.txt) and [Scopus](search_strings/scopus_search_string.txt).
- **Figure 2.** The [screening workbook](screening/screening_flow_counts.xlsx) provides flow counts and individual decisions for the 827 records that passed initial topic screening. Publication-type assessment excluded 52 review articles and one review protocol. Scope reassessment excluded 66 of the remaining 774 records. The final set includes four records retained for descriptive analysis based on their titles and abstracts.
- **Figures 3 and 4.** The [included-record workbook](records/included_708_records.xlsx) gives the retained records and codes. The [figure data workbook](figure_data/figure_data.xlsx) gives annual counts and distributions by species group and primary pipeline stage. See the [species codebook](coding/species_coding_scheme.xlsx) and the [pipeline-stage codebook](coding/pipeline_stage_coding_scheme.xlsx). Each record contributes once to each of the two distributions in Figure 4. When a study spans stages, the stated objective and the main evaluated output determine the primary stage.
- **Figure 5.** The [VOSviewer workbook](vosviewer/vosviewer_data.xlsx) includes the map, weighted links, links shown in Figure 5, and record-level normalized matches to the 20 selected keywords. Use the [overlay map](vosviewer/Figure_5_708_overlay_map.txt), [network shown in Figure 5](vosviewer/Figure_5_708_network_min3.txt), and [color file](vosviewer/year_colors.txt) in VOSviewer. The [full network](vosviewer/Figure_5_708_network.txt) provides all 166 pairs with positive counts among the 20 keywords.
- **Manuscript references.** The [reference-list workbook](records/cited_100_references.xlsx) contains the 100 works cited in the revised manuscript, including works cited for the narrative synthesis or methodological background.

## Keyword normalization and counting

Of the 708 records, 633 contained keyword data. Keyword fields were split at semicolons after removing any appended BibTeX metadata. Unicode characters, capitalization, internal whitespace, nonbreaking hyphens, and the spelling variants `behaviour` and `behavior` were standardized. Each normalized keyword was counted once per record, and each keyword pair was counted once per shared record. All 20 selected keywords occurred in at least eight records. Node size reflects occurrences, the overlay color reflects mean publication year, and Figure 5 shows links with at least three shared records.

## Historical files

The previous [initial record file](records/initial_records.xlsx), [827-record screening input](records/included_827_records.xlsx), and [earlier reference-list workbook](records/cited_144_references.xlsx) remain available for comparison with the earlier revision. The final analyses use the files listed above.

## Notes on database licensing

The full raw records exported from Web of Science Core Collection and Scopus are not redistributed in their original complete form because of database licensing restrictions. The files provided here include derived bibliometric metadata, screening information, coding categories, and figure data used to support the analyses reported in the manuscript.

## Code availability

No custom model-training code was generated in this review. Bibliometric visualization was conducted using VOSviewer.
