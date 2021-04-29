# Mushroom Species Classification
It is only recently that interest in mycology has gathered some momentum. Today, there is active research in the medicinal use of mushrooms [1], their role in ecosystems, and their potential use in industry. As interest in mycology grows, more amateur enthusiasts become tempted to grab a mushroom that, although appears edible at first sight, might contain highly toxic agents that may result in certain death. Even experienced mycologists must do thorough testing on a specimen to be certain about the dangers of eating or even touching it. According to a 2018 study, on a yearly average, 7428 persons suffer from minor harm while eating wild mushrooms, 39 experience major harm, and three dies [2] These numbers are only bound to increase as interest in mushrooms grows unless we manage to develop a simple set of rules to distinguish the mushrooms that would be part of a delicious meal from the ones that would send you to the hospital.

Furthermore, we can go beyond just classifying the edibility of a mushroom and classify a specimen up to the genus or even species level

The main challenge with this approach is that it is nearly impossible to identify a mushroom with image data alone. According to Colin Davidson, a mushroom forager with a PhD in microbiology, an edible mushroom and a poisonous one could look identical and could only be distinguished by looking at what color arises from bruising and/or what the mushroom smells like [3].

## Data

The following data set will be used to test our approaches:

* Mushroom Dataset [4] (Collected in 1981): Includes descriptions of hypothetical samples corresponding to 23 species of gilled mushrooms in the Agaricus and Lepiota family. Each species is identified as definitely edible, definitely poisonous, or unknown edibility (8124 instances). https://archive.ics.uci.edu/ml/datasets/mushroom

As far as we know, and after a thorough search, this is the only publicly available, concise, mushroom dataset.


## References
1. Valverde, M. E., Hernández-Pérez, T., & Paredes-López, O. (2015). Edible mushrooms: improving human health and promoting quality life. International journal of microbiology, 2015, 376387. doi:10.1155/2015/376387
2. William E. Brandenburg & Karlee J. Ward (2018) Mushroom poisoning epidemiology in the United States, Mycologia, 110:4, 637-641, DOI: 10.1080/00275514.2018.1479561
3. https://www.theverge.com/2017/7/28/16054834/mushroom-identifying-app-machine-vision-ai-dangerous
4. Jeff Schlimmer (1987). UCI Machine Learning Repository [http://archive.ics.uci.edu/ml].