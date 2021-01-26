# Copy/paste from the previous repos issue comments for documentation purposes.

I hope to add the following metrics, based on the [CDC "SARS-CoV-2 transmission metrics webinar" of July 27](https://www.cdc.gov/coronavirus/2019-ncov/downloads/global-covid-19/SARS-CoV-2-Transmission-Metrics.pdf) (pg 27-45). Although these metrics are simplistic, we can modify them for our use case (particularly, how they calc the slop irks me, but I don't know why, exactly). However, they have a nice statement of thresholds for doing a color coded snapshot metric.

- [x] Incidence #: 2-week sum of normalized new cases
- [x] Slope: slope of spline of 3d(?) avg of normalized new cases(*)

* seems convoluted, but I'll give it a shot and compare to other ways of calculating the slope

Metric threshold levels:

**Incidence (n)**
- low: n < 10
- moderate: 10 <= n < 50
- moderate high: 50 <= n < 100
- high: n > 100
- alt: n<10 is low, n>10 is elevated

**Slope (m)**
- increasing: m > 0.1
- plateau: 0 < m < 0.1
- decreasing: m < 0

both CDC incidence and slope of 3 day SMA (trajectory) are plotted. Not sure how useful the CDC trajectory is for our small sample size, 3 days most likely isn't anywhere near enough smoothing. Will continue examining in order to make a recommendation for status indicator metrics.

closing this and will have to open a new issue to chose the correct metric(s)