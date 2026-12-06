# Air pollution in Auvergne-Rhône-Alpes : using clustering to distinguish different environmental profiles

Atmospheric pollution is not due to a single particle, nor described thanks to a single indicator. Indeed, different types of polluants are due to different emission sources and linked to different environmental and/or sanitary impacts. It is thus impossible to describe environmental pollution through a single indicator. However, in order to inform public action, it is interesting to spatialize those different polluants and estimate their intensity. For this project, I used open data on atmospheric pollution in the Auvergne-Rhône-Alpes region in order to establish different environmental profils using unsupervised clustering. 

I worked at the "communes" (cities) scale. Therefore, I calculated the mean values of different polluants' concentration (sulfur dioxide, nitrogen dioxide, PM10 and PM2,5) for each city of the region. I then mapped the distribution of those different polluants, using a color gradient to represent the relative intensity of the pollution (cf. maps below).

[![Atmospheric concentration of four different polluants](images/pollution_air_distrib.png)](images/pollution_air_distrib.png)

I then used the K-means method, to carry out unsupervised clustering and distinguish different environmental profiles. The map below classifies all the cities of Auvergne-Rhône-Alpes into five different environmental profiles. Those profiles are shown below and each presents its own environmental issues. Clustering is interesting because it can help inform, simplify and rationalize public action.

[![Clustered cities](images/carte_clustering.png)](images/carte_clustering.png)
[![Environmental profiles](images/profils.png)](images/profils.png)

## Data
Atmo France, Institut Géographique National



