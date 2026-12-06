# Where Did the Shorebirds Go After the Saemangeum Seawall?

## 1. Introduction

### Shorebirds need tidal flats
Most shorebirds in Korea are migrating birds. Every year, they fly thousands of kilometers between their winter homes in Australia and Southeast Asia and their breeding areas in Siberia and Alaska. This route is called the East Asian–Australasian Flyway. On the way, they stop on the tidal flats of the Yellow Sea in spring and fall. At low tide, the mud is exposed, and the birds eat clams, worms, and other small animals that live in it. These stops give them the energy to finish their journey (Lee et al., 2018).

However, these tidal flats are disappearing. Using satellite images, Murray et al. (2014) found that 28% of the tidal flats in the Yellow Sea that existed in the 1980s were gone by the late 2000s, mostly because of land reclamation for cities, industry, and farms. Shorebirds that depend on Yellow Sea tidal flats are also declining quickly (Studds et al., 2017).

### The Saemangeum seawall
Saemangeum, on the west coast of South Korea, was one of the most important stops for shorebirds in the Yellow Sea. Before the seawall, it supported at least 330,000 shorebirds every year, including about 30% of the world population of Great Knots (*Calidris tenuirostris*) (Moores et al., 2016). In April 2006, a 33 km seawall closed the bay from the sea. After that, shorebird numbers at Saemangeum dropped by about 95% (Lee et al., 2018).

Right next to Saemangeum, to the north, is the Geum Estuary. Its tidal flats are still open to the sea, and the tidal flats on its north side (Seocheon Getbol) became a UNESCO World Heritage Site in 2021 (UNESCO, 2021). Because it is so close, the Geum Estuary is the most likely place for the birds to go if they moved.

**Research question:** How did land cover change inside the Saemangeum seawall, and did shorebird records move from Saemangeum to the Geum Estuary?

## 2. Study Area

<iframe src="img/saemangeum-site-map.html" width="100%" height="470px" frameborder="0" scrolling="no"></iframe>

*Figure 1. The two study sites. Red: the area inside the Saemangeum seawall. Yellow: the Geum Estuary, including Yubu Island and the Janghang coast. Basemap: Esri World Imagery.*

I drew both areas by hand on [geojson.io](https://geojson.io) using satellite images. The Saemangeum area follows the seawall. The Geum Estuary area covers the tidal flats between the river mouth and the open sea. The two areas do not overlap.

## 3. Data and Methods

### Land cover
- **Data:** I used the official land cover maps from the Korean Ministry of Environment (Environmental Geographic Information Service). I used the Level 1 maps, which have 30 m pixels and seven classes: Urban, Agriculture, Forest, Grassland, Wetland, Barren, and Water. I used three maps, for 2001, 2010, and 2019. They show the bay before, just after, and long after the seawall was closed.
- **Preparation:** Each map comes as 49 separate sheets. I merged the sheets into one file for each year in ArcGIS Pro. The steps are written in the notebook.
- **Analysis:** In Python, I clipped each map to the Saemangeum area, counted the pixels of each class, and changed the counts to area (one pixel = 0.0009 km²).

### Shorebird records
- **Data:** I downloaded all records of the sandpiper family (Scolopacidae) in South Korea from 2000 to 2025 from the Global Biodiversity Information Facility (GBIF). I used the family, not one species, because there were too few records of one species at these sites.
- **Analysis:** I kept the records that fall inside each study area. The number of GBIF records in Korea grew a lot over time, from 75 in 2000 to more than 15,000 in 2025, because more people use apps like eBird. So I did not use the raw number of records. Instead, I calculated the **share**: the records in each site divided by all records in Korea in the same period. There were only a few records in each year, so I put the years into four periods: 2000–2005 (before the seawall closed), 2006–2012, 2013–2019, and 2020–2025.

### Why not NDBI or administrative boundaries?
At first, I planned to use the Normalized Difference Built-up Index (NDBI) from satellite images to find new land inside the seawall. However, NDBI cannot tell water from tidal flats well, and the change from tidal flat to land is the main point of this project. So I used the official land cover maps instead. I also did not use city or county boundaries, because many shorebird records are on tidal flats outside these boundaries. Drawing my own areas around the tidal flats was more accurate.

### How this goes beyond the class assignments
In class, we used NDVI to look at vegetation, and GBIF to look at one species over one year. In this project, I used a new dataset (Korean land cover maps), combined a raster dataset with GBIF records, used a whole bird family over 26 years, and compared two sites. I also used the share of records instead of the raw count, to make years with very different numbers of records comparable.

The full code is available in [this notebook](https://github.com/JJH1130/jjh1130.github.io/blob/main/notebooks/saemangeum-shorebirds.ipynb).

## 4. Results

### Water inside the seawall became land

<iframe src="img/saemangeum-landcover-maps.html" width="100%" height="400px" frameborder="0" scrolling="no"></iframe>

*Figure 2. Land cover inside and around the Saemangeum seawall in 2001, 2010, and 2019. The black line is the Saemangeum study area.*

In 2001 and 2010, almost all of the area inside the seawall was water. In these two maps, the tidal flats are also in the Water class. By 2019, a lot of new land appeared, especially wetland (purple), barren land (light blue), and agriculture (yellow) in the south and east.

<iframe src="img/saemangeum-landcover-area.html" width="100%" height="380px" frameborder="0" scrolling="no"></iframe>

*Figure 3. Area of each land cover class inside the Saemangeum seawall (except water), 2001, 2010, and 2019.*

From 2001 to 2019, water went down from 250.6 km² to 188.2 km², a loss of about 62 km². Water is not shown in Figure 3, because it is much larger than the other classes. Almost all of this area became other classes:

| Class | 2001 (km²) | 2010 (km²) | 2019 (km²) | Change |
|---|---|---|---|---|
| Water | 250.6 | 247.8 | 188.2 | −62.4 |
| Wetland | 18.3 | 18.2 | 48.3 | +30.0 |
| Barren | 2.0 | 3.1 | 19.3 | +17.3 |
| Agriculture | 1.1 | 1.0 | 10.8 | +9.7 |
| Urban | 2.0 | 3.8 | 5.0 | +3.0 |
| Grassland | 0.8 | 0.9 | 3.3 | +2.4 |
| Forest | 1.6 | 1.6 | 1.5 | 0.0 |

Most of the change happened between 2010 and 2019, a few years after the seawall was closed.

### Shorebird records moved toward the Geum Estuary

<iframe src="img/saemangeum-shorebird-share.html" width="100%" height="400px" frameborder="0" scrolling="no"></iframe>

*Figure 4. Share of all GBIF shorebird (Scolopacidae) records in Korea found in each site, by period.*

| Period | Records in Korea | Saemangeum share | Geum Estuary share |
|---|---|---|---|
| 2000–2005 | 1,159 | 2.7% | 7.7% |
| 2006–2012 | 1,789 | 1.6% | 22.7% |
| 2013–2019 | 9,304 | 1.7% | 21.6% |
| 2020–2025 | 46,694 | 0.7% | 12.0% |

After the seawall closed in 2006, the Saemangeum share went down from 2.7% to 1.6%, and it was the lowest (0.7%) in the last period. At the same time, the Geum Estuary share went up about three times, from 7.7% to 22.7%. In 2020–2025, both shares went down. This is likely because the number of records grew very fast all over Korea (from 9,304 to 46,694), so any one site became a smaller part of the total. Still, the Geum Estuary share in the last period was higher than before the seawall.

## 5. Discussion

### The tidal flats, not just the water, were lost
The land cover maps show that about 62 km² of water inside the seawall became land. In the 2001 and 2010 maps, the tidal flats are part of the Water class, so this loss also includes tidal flats, which are the feeding ground of shorebirds. After the seawall closed, the tidal range inside it dropped sharply (Lee et al., 2008). Some flats were always exposed, and some were always under water. On the exposed flats, all the small animals that live in the mud died within 120 days because of the hot summer (Koo et al., 2008). Inside the lake, the water became low in oxygen because the sluice gates were closed for a long time, and most bottom animals were gone in the summers of 2016 and 2018 (Sato et al., 2019). So the problem was not only that the water became land. The food that shorebirds depend on was also lost.

### More wetland does not mean more shorebird habitat
Wetland increased by 30 km², but this does not mean better habitat for shorebirds. On newly reclaimed land in Saemangeum, salt-tolerant plants such as sea aster and common reed grew, and the plant cover changed with how salty the soil was (Kim et al., 2012). This "wetland" is covered by plants and is no longer flooded by the tide. Shorebirds need open mud that is exposed at low tide, so this kind of wetland cannot replace the tidal flats. The new barren land and farmland also cannot replace them.

### Did the birds move to the Geum Estuary?
The Geum Estuary share went up after 2006, which fits the idea that some birds started to use the nearby tidal flats instead. However, this result should be read with care. Lee et al. (2018) counted shorebirds in both areas from 2004 to 2013. They found that the number of shorebirds in the Geum Estuary went up by only 5–20%, while the number at Saemangeum dropped by about 95%. The increase in the Geum Estuary was much too small to make up for the loss. Moores et al. (2016) also found no evidence that most of the shorebirds from Saemangeum moved to other sites in Korea, and suggested that more birds died instead.

In my results, the Geum Estuary share went up about three times, which is much more than the 5–20% increase in bird counts. This suggests that the GBIF share also shows where birdwatchers went. After the seawall closed, people who used to watch birds at Saemangeum may have moved to Yubu Island and the Geum Estuary. So my results agree with past studies that Saemangeum lost its shorebirds, but they cannot show that the birds actually moved.

This shows why the remaining tidal flats, like the Geum Estuary, are so important. They are now one of the few places nearby where shorebirds can still feed.

## 6. Limitations
- **GBIF records are not bird counts:** GBIF shows where people saw and reported birds. It depends on how many people visited each site, so it is not the same as the number of birds.
- **Few early records:** There were only 1,159 records in Korea in 2000–2005. With so few records, one survey can change the share a lot.
- **Tidal flats in the Water class:** In the 2001 and 2010 maps, tidal flats are in the Water class. So I could not measure exactly how much tidal flat was lost.
- **Other environmental factors:** I did not include other factors that can affect shorebirds, such as food in the mud, water quality, climate, or human disturbance. Changes along the whole flyway, such as tidal flat loss in other parts of the Yellow Sea, can also affect the number of birds that reach Korea (Studds et al., 2017).
- **Hand-drawn study areas:** I drew both study areas by hand, so they include some land and may miss some tidal flats.

In future work, it would be good to compare these results with long-term bird count surveys, and to use records per checklist to control for birdwatcher effort.

## 7. Conclusion
After the Saemangeum seawall was closed in 2006, about 62 km² of water and tidal flats inside it became wetland, barren land, and farmland. The share of shorebird records at Saemangeum went down, while the share in the nearby Geum Estuary went up. However, past bird counts show that the Geum Estuary did not gain nearly enough birds to make up for the loss. The tidal flats of Saemangeum were lost, and the remaining tidal flats nearby are now even more important for migrating shorebirds.

## References
- GBIF.org (2026). *GBIF Occurrence Download* (Scolopacidae, South Korea, 2000–2025), download key 0011495-261118162104854.
- Kim, S., Kim, T.-K., Jeong, J.-H., Yang, C.-H., Lee, J.-H., Choi, W.-Y., Kim, Y.-D., Kim, S.-J., & Seong, K.-Y. (2012). Characteristics of vegetation on soils having different salinity in recently reclaimed Saemangeum region of Korea. *Korean Journal of Weed Science, 32*(1), 1–9. https://doi.org/10.5660/KJWS.2012.32.1.1
- Koo, B.-J., Shin, S.-H., & Lee, S. (2008). Changes in benthic macrofauna of the Saemangeum tidal flat as result of a drastic tidal reduction. *Ocean and Polar Research, 30*(4), 485–495. https://doi.org/10.4217/OPR.2008.30.4.485
- Korean Ministry of Environment. *Land cover maps (Level 1, 30 m), 2001, 2010, and 2019*. Environmental Geographic Information Service (EGIS).
- Lee, J. K., Chung, O.-S., Park, J.-Y., Kim, H.-J., Hur, W.-H., Kim, S.-H., & Kim, J.-H. (2018). Effects of the Saemangeum Reclamation Project on migratory shorebird staging in the Saemangeum and Geum Estuaries, South Korea. *Bird Conservation International, 28*(2), 238–250. https://doi.org/10.1017/S0959270916000605
- Lee, S., Lie, H.-J., Song, K.-M., Cho, C.-H., & Lim, E.-P. (2008). Tidal modification and its effect on sluice-gate outflow after completion of the Saemangeum dike, South Korea. *Journal of Oceanography, 64*(5), 763–776. https://doi.org/10.1007/s10872-008-0064-7
- Moores, N., Rogers, D. I., Rogers, K., & Hansbro, P. M. (2016). Reclamation of tidal flats and shorebird declines in Saemangeum and elsewhere in the Republic of Korea. *Emu, 116*(2), 136–146. https://doi.org/10.1071/MU16006
- Murray, N. J., Clemens, R. S., Phinn, S. R., Possingham, H. P., & Fuller, R. A. (2014). Tracking the rapid loss of tidal wetlands in the Yellow Sea. *Frontiers in Ecology and the Environment, 12*(5), 267–272. https://doi.org/10.1890/130260
- Sato, S., Hong, J.-S., & Kim, S.-H. (2019). Macrobenthic faunal change after dike construction in Saemangeum Lake, South Korea, with special emphasis on mollusks. *Plankton and Benthos Research, 14*(4), 251–260. https://doi.org/10.3800/pbr.14.251
- Studds, C. E., Kendall, B. E., Murray, N. J., et al. (2017). Rapid population decline in migratory shorebirds relying on Yellow Sea tidal mudflats as stopover sites. *Nature Communications, 8*, 14895. https://doi.org/10.1038/ncomms14895
- UNESCO World Heritage Committee (2021). *Decision 44 COM 8B.6: Getbol, Korean Tidal Flats (Republic of Korea)*. https://whc.unesco.org/en/decisions/7925
