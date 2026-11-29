# Tree cover evolution in and out of a protected area : long term analysis of orthoimagery

For this short part of a project on Pyrenean forest, I wanted to discuss the evolution of tree cover in and out of a protected area (restricted area of a Parc National, and periphery of said Parc National). In order to achieve this project I used orthoimagery and photo-interpretation over two 1x1km squares. The squares, as shown below, were selected according to their localisation. The hatched area is the restricted area of the Parc National. 

[![Selected areas](images/selected_areas.png)](images/selected_areas)

Orthoimageries of tree cover were analysed by photo-interpretation. I compared imagery produced between 1950 and 1965 (around the time when the Parc was created) to new imagery, produced in 2020. In order to distinguish different vegetation types (herbaceous, shrubs, deciduous, coniferous, mixed), I carried out a quick literature review. This notably gave me tools to classify trees according to their tint and their texture (Ghaith, A., 2018; Othmani, A., 2014). As shown below, deciduous trees are often very close to each other and show a homogenous texture, whereas conifers are darker and their disposition and texture is more heterogenous.

[![Elements of tree photo-interpretation](images/trees_photointerpretation)](images/trees_photointerpretation)

I then vectorized the surface of my two 1x1km squares according to the vegetation cover (cf. map below), and then led some statistical analysis to compare the evolution of tree cover in both squares. 

[![Vectorized areas](images/vectorized_areas)](images/vectorized_areas)

I found that, overall, tree cover had grown by 81% in the restricted area of the Parc National, whereas it had only grown by 32% in its periphery. Specifically, coniferous trees grew a lot over the 60 years of protection in the restricted area of the Parc National. This is probably linked to the restriction of usage in the area, and the resulting agricultural abandonment.

## Data
Institut Géographique National

## Cited literature
- Ghaith, A., Identification des forêts matures à partir d’images à haute et très haute résolution spatiale, Mémoire de stage de fin d’étude, Géographie, Université de Grenoble Alpes, 2018.
- Othmani, A., Identification automatisée des espèces d’arbres dans des scans lasers 3D réalisés en forêt, Thèse de doctorat, Instrumentation et Informatique de l’Image, Université de Bourgogne, 2014.
