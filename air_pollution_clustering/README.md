# Air pollution in Auvergne-Rhône-Alpes : using clustering to distinguish different environmental profiles

Atmospheric pollution is not due to a single particle, nor described thanks to a single indicator. Indeed, different types of pollutants are due to different emission sources and linked to different environmental and/or sanitary impacts. It is thus impossible to describe environmental pollution through a single indicator. However, in order to inform public action, it is interesting to spatialize those different pollutants and estimate their intensity. For this project, I used open data on atmospheric pollution in the Auvergne-Rhône-Alpes region in order to establish different environmental profiles using unsupervised clustering. 

I worked at the municipalities (communes) scale. Therefore, I calculated the mean values of different pollutants' concentration (sulfur dioxide, nitrogen dioxide, PM10 and PM2,5) for each city of the region. For the cities in which there is no data collected, I interpolated the values collected located around. I then mapped the distribution of those different pollutants, using a color gradient to represent the relative intensity of the pollution (cf. maps below).

[![Atmospheric concentration of four different pollutants](images/pollution_air_distrib.png)](images/pollution_air_distrib.png)

I then used the K-means method, to carry out unsupervised clustering and distinguish different environmental profiles. The map below classifies all the cities of Auvergne-Rhône-Alpes into five different environmental profiles. Those profiles are shown below and each presents its own environmental issues. Clustering is interesting because it can help inform, simplify and rationalize public action.

[![Clustered cities](images/carte_clustering.png)](images/carte_clustering.png)
[![Environmental profiles](images/profils.png)](images/profils.png)

## Data
Atmo France, Institut Géographique National



