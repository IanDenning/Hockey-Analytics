# Hockey Analytics: Work in Progress

Smaller hockey projects and experiments. Finished projects get their own repositories:

- **[nhl-salary-projection](https://github.com/IanDenning/nhl-salary-projection)**: a three-layer NHL salary model (regression, percentile player cards, Euclidean comparables)
- **[nhl-sophomore-slump](https://github.com/IanDenning/nhl-sophomore-slump)**: do Calder Trophy candidates really slump in year two?

---

## 🚧 Evan Bouchard Player Profile (in progress)

How does Evan Bouchard compare with the league's elite defensemen: Makar, Quinn Hughes, Hutson, Werenski, Dahlin, Heiskanen and McAvoy? The profile uses 2023-26 regular-season percentiles from the [nhl-salary-projection](https://github.com/IanDenning/nhl-salary-projection) master sheets.

**Done so far:**
- **Points per 60 rank plot:** where Bouchard and the elite group sit among all NHL defensemen
- **Radar charts:** Bouchard vs. the elite group on defensive zone exits, puck breakouts and team defense

![Bouchard defensive zone exits radar](Evan%20Bouchard/bouchard_radar_zone_exits.png)

**Still to do:** a written profile pulling the charts together, plus the player card and comparables from the salary model.

Data: Natural Stat Trick (on-ice and individual stats) and Corey Sznajder's All Three Zones Project (zone exits). Data files are not included.
