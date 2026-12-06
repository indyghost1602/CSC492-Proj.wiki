# Reading


## Initial sources

1. **Spring Boot Reference Documentation** — documents the framework used to implement the web application and helps justify the controller, template, and configuration choices.
   - <https://docs.spring.io/spring-boot/documentation.html>
2. **Spring Data JPA Reference Documentation** — explains the repository and persistence approach used for genre and song data.
   - <https://docs.spring.io/spring-data/jpa/reference/>
3. **Thymeleaf Documentation** — informs the server-rendered page design and the way application data is displayed in the interface.
   - <https://www.thymeleaf.org/documentation.html>
4. **Ben Shneiderman, “The Eyes Have It: A Task by Data Type Taxonomy for Information Visualizations”** — provides a framework for thinking about overview, zoom, filtering, and details when users explore structured information.
   - <https://www.cs.umd.edu/~ben/papers/Shneiderman1996-eyes.pdf>
## List of Sources For Music Genres
1. **Ogihara, M., and T. Li. (2005). Music Genre Classification with Taxonomy. ICASSP 2005.** - This paper is the most direct match for the family-tree project. It treats genre classification as hierarchical rather than flat and argues that a taxonomy captures dependence relationships between genres. Its experiments report improved classification when taxonomy information is used. The paper also discusses generating taxonomies from classification behavior. 
- <https://ieeexplore.ieee.org/abstract/document/1416274>
2. **Hennequin, R., Royo-Letelier, J., and Moussallam, M. (2018). Audio Based Disambiguation of Music Genre Tags. ISMIR 2018.** - The authors learn genre embeddings from audio and semantic annotations. They use the learned representation to identify duplicate or ambiguous tags, translate between tag systems, and infer hierarchical taxonomies. The work is valuable because it treats genre labels as imperfect metadata rather than as fixed, universally consistent categories.
- <https://arxiv.org/abs/1809.07256>
3. **Corrêa, D. C., Saito, J. H., and Costa, L. da F. (2010). Musical Genres: Beating to the Rhythms of Different Drums. New Journal of Physics, 12, 053030.** -This article examines automatic single-label and multi-label music-genre classification using rhythm-based features and complex-network representations. It emphasizes that there is no definitive taxonomy and that one piece can be associated with multiple genres. The results also suggest that subgenres can emerge from patterns within broader categories.
- <https://doi.org/10.1088/1367-2630/12/5/053030>
4. **Vlegels, J., and Lievens, J. (2017). Music Classification, Genres, and Taste Patterns: A Ground-up Network Analysis on the Clustering of Artist Preferences. Poetics, 60, 76–89.** - This study questions the use of predetermined genre lists for measuring music taste. Using a two-mode network of people and artists, it identifies clusters based on actual artist preferences. The authors argue that listeners combine specific elements within and across genre boundaries, and that broad genre lists can hide these combinations.
- <https://doi.org/10.1016/j.poetic.2016.08.004>
5. **Defferrard, M., Benzi, K., Vandergheynst, P., and Bresson, X. (2017). FMA: A Dataset for Music Analysis. ISMIR 2017.** - FMA is a large, openly documented dataset containing audio, artist information, album information, genres, tags, and other metadata. It was designed to support tasks such as genre recognition, recommendation, annotation, and unsupervised categorization. The paper is useful as a bridge between a small classroom seed dataset and a larger evaluation dataset.
- <https://doi.org/10.5281/zenodo.1414728>
6. **Tzanetakis, G., and Cook, P. (2002). Musical Genre Classification of Audio Signals. IEEE Transactions on Speech and Audio Processing, 10(5), 293–302.** - This foundational article describes genre as a human-created categorical label associated with shared instrumentation, rhythmic structure, and harmonic content. It presents automatic classification using audio features and notes that genre hierarchies are commonly used to organize large music collections.
- <https://doi.org/10.1109/TSA.2002.800560>
7. **Coscia, M. (2024). Node Attribute Analysis for Cultural Data Analytics: A Case Study on Italian XX–XXI Century Music. Applied Network Science, 9, 56.** - Coscia studies music as a complex network of bands and relationships, then analyzes genre attributes across that network. The work examines which genres concentrate or spread, how genre patterns vary across time and regions, and how coherent clusters of genres or eras can be identified.
- <https://doi.org/10.1007/s41109-024-00669-5>
8. **Xu, X., Lomi, A., and Stadtfeld, C. (2025). The Dual Clustering of Tastes and Ties: Extending the Notion of Relational Similarity in Cultural Fields. Poetics, 110, 102003.** - This recent study analyzes music preferences together with social-network ties. It finds that genre boundaries can look sharper when preferences are considered alone and more connected or blurred when social relationships are included. The result shows that the shape of a genre space depends on what relationships are modeled.
- <https://doi.org/10.1016/j.poetic.2025.102003>
9. **Oramas, S., Nieto, O., Barbieri, F., and Serra, X. (2017). Multi-label Music Genre Classification from Audio, Text, and Images Using Deep Features. ISMIR 2017.** - The authors introduce MuMu, a dataset of more than 31,000 albums assigned to fine-grained and potentially overlapping genre labels. Their experiments combine audio, text reviews, and cover images. The paper shows that different modalities provide different genre evidence and that combining them improves multi-label classification.
- <https://arxiv.org/abs/1707.04916>
10. **Kim, J., Won, M., Serra, X., and Liem, C. C. S. (2018). Transfer Learning of Artist Group Factors to Musical Genre Classification. WWW 2018 Companion.** - This paper emphasizes that genre labels are subjective, noisy, and inter-correlated. It uses artist-related information during training to improve genre classification while considering that artist labels may not be available at prediction time. The work highlights the difficulty of treating genre as a perfectly clean target.
- <https://arxiv.org/abs/1805.02043>



