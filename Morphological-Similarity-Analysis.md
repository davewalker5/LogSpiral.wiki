## Overview

Once shells have been classified using the computational taxonomy, those classifications can be compared to quantify morphological similarity.

Rather than analysing the generated meshes directly, the similarity calculation operates entirely from the classification metadata attached to each preset. Every shell is therefore represented by a consistent set of morphological characteristics, allowing all presets to be compared objectively.

This produces a reproducible morphospace describing how closely related different shell forms are according to their computational classification.

| Shell                                          | Ammonite-Like Shell | Annulated Orthocone-Like Shell | Crioceratite-Like Shell | Orthocone-Like Shell (cyrtocone) | Flared Shell | Nautilus-Like Shell | Orthocone-Like Shell (orthocone) | Ramshorn-Like Shell | Serpenticone Ammonite-Like Shell | Nautilus-Like Shell with Smooth Surface | Turritella-Like Tower Shell (turritella-helix) | Turritella-Like Tower Shell (turritella) |
| ---------------------------------------------- | ------------------: | -----------------------------: | ----------------------: | -------------------------------: | -----------: | ------------------: | -------------------------------: | ------------------: | -------------------------------: | --------------------------------------: | ---------------------------------------------: | ---------------------------------------: |
| Ammonite-Like Shell                            |                100% |                             0% |                   33.3% |                               0% |        12.5% |               33.3% |                               0% |                 50% |                            66.7% |                                   33.3% |                                             0% |                                    14.3% |
| Annulated Orthocone-Like Shell                 |                  0% |                           100% |                      0% |                              60% |           0% |                  0% |                             100% |                  0% |                               0% |                                      0% |                                             0% |                                       0% |
| Crioceratite-Like Shell                        |               33.3% |                             0% |                    100% |                               0% |        12.5% |               16.7% |                               0% |               16.7% |                            33.3% |                                   16.7% |                                             0% |                                    14.3% |
| Orthocone-Like Shell (cyrtocone)               |                  0% |                            60% |                      0% |                             100% |           0% |                  0% |                              60% |                  0% |                               0% |                                      0% |                                             0% |                                       0% |
| Flared Shell                                   |               12.5% |                             0% |                   12.5% |                               0% |         100% |               12.5% |                               0% |                 25% |                            12.5% |                                   12.5% |                                          14.3% |                                    28.6% |
| Nautilus-Like Shell                            |               33.3% |                             0% |                   16.7% |                               0% |        12.5% |                100% |                               0% |               33.3% |                            33.3% |                                    100% |                                             0% |                                    14.3% |
| Orthocone-Like Shell (orthocone)               |                  0% |                           100% |                      0% |                              60% |           0% |                  0% |                             100% |                  0% |                               0% |                                      0% |                                             0% |                                       0% |
| Ramshorn-Like Shell                            |                 50% |                             0% |                   16.7% |                               0% |          25% |               33.3% |                               0% |                100% |                            66.7% |                                   33.3% |                                          14.3% |                                    28.6% |
| Serpenticone Ammonite-Like Shell               |               66.7% |                             0% |                   33.3% |                               0% |        12.5% |               33.3% |                               0% |               66.7% |                             100% |                                   33.3% |                                             0% |                                    14.3% |
| Nautilus-Like Shell with Smooth Surface        |               33.3% |                             0% |                   16.7% |                               0% |        12.5% |                100% |                               0% |               33.3% |                            33.3% |                                    100% |                                             0% |                                    14.3% |
| Turritella-Like Tower Shell (turritella-helix) |                  0% |                             0% |                      0% |                               0% |        14.3% |                  0% |                               0% |               14.3% |                               0% |                                      0% |                                           100% |                                    83.3% |
| Turritella-Like Tower Shell (turritella)       |               14.3% |                             0% |                   14.3% |                               0% |        28.6% |               14.3% |                               0% |               28.6% |                            14.3% |                                   14.3% |                                          83.3% |                                     100% |

## Similarity Calculation

Each shell is described by a number of morphological characteristics, including features such as:

- Morphological family
- Growth geometry
- Overall shell form
- Coiling style
- Umbilicus
- Whorl contact
- Growth axis
- Spire morphology
- Aperture form

Each characteristic contributes to an overall similarity score.

By default every characteristic contributes equally, although the weighting scheme is configurable.

The algorithm compares the classification values for every possible pair of shells and computes

```
             Matching weighted characteristics
Similarity = ---------------------------------
             Total available weighting
```

The result is expressed as a percentage between **0%** (no shared characteristics) and **100%** (identical classification).

Because the calculation operates entirely from metadata, no mesh geometry or rendered images are analysed.

## Weighting

The weighting configuration is stored separately from the comparison algorithm:

```
_data/config/morphological-similarity-weights.config
```

By default every characteristic has a weight of **1**, giving all classification dimensions equal importance.

Separating the weighting configuration from the implementation allows alternative similarity metrics to be explored without modifying the comparison code.

Future investigations may choose to emphasise certain characteristics (for example shell geometry or overall form) more strongly than others.

## Generated Outputs

The similarity calculator produces several complementary outputs.

### Markdown Report

A human-readable report containing:

- Similarity matrix
- Nearest neighbours
- Pairwise comparisons
- Explanation of matching and differing characteristics

### CSV Files

Machine-readable tables suitable for further analysis. Generated outputs include:

- Similarity matrix
- Nearest-neighbour summary
- Pairwise comparisons

### JSON

Complete machine-readable representation of the analysis. This is intended for downstream processing or visualisation.

### Visualisations

Two graphical summaries are produced automatically.

#### Similarity Matrix

The similarity matrix provides an overview of every pairwise comparison.

Colour intensity represents increasing morphological similarity, making clusters of related shell forms immediately visible.

![Morphological Similarity Matrix](https://github.com/davewalker5/LogSpiral/blob/main/images/similarity-matrix.png)

#### Morphological Dendrogram

The dendrogram performs hierarchical clustering using the calculated similarity scores.

Rather than assigning shells to predefined groups, the dendrogram allows natural relationships to emerge directly from the classification data.

Branch heights indicate the similarity level at which shells or groups merge.

![Morphological Similarity Matrix](https://github.com/davewalker5/LogSpiral/blob/main/images/similarity-dendrogram.png)

## Interpretation

The similarity analysis complements the computational taxonomy.

Where the taxonomy describes each shell independently, the similarity calculation measures relationships between them.

Several expected relationships naturally emerge:

- Orthocone and annulated orthocone form an identical pair because they currently differ only in surface ornamentation.
- Nautilus and smooth Nautilus are identical because ornamentation is intentionally excluded from the classification.
- Ammonites cluster naturally with serpenticones.
- Turritella variants form their own closely related group.
- Ramshorn shells cluster near ammonites through convergent planispiral morphology despite belonging to a different biological lineage.

The analysis therefore measures **morphological similarity rather than evolutionary relationship**, making it a useful computational tool for exploring shell form.

## Command-Line Usage

To generate the standard Markdown report:

```bash
python scripts/calculate-morphological-similarity.py --markdown data/outputs/similarity.md
```

Additional outputs may be generated independently.

| Option            | Short | Description                         |
| ----------------- | ----: | ----------------------------------- |
| --input           |    -i | Folder containing preset JSON files |
| --weights         |    -w | Weighting configuration             |
| --markdown        |   -md | Markdown report                     |
| --matrix-csv      |   -mc | Similarity matrix CSV               |
| --matrix-plot     |   -mp | Similarity matrix image             |
| --dendrogram-plot |   -dp | Hierarchical clustering image       |
| --pairwise-csv    |   -pc | Pairwise comparison CSV             |
| --nearest-csv     |   -nc | Nearest-neighbour CSV               |
| --json            |    -j | Machine-readable JSON output        |

## Clustering Method

The dendrogram uses average-linkage hierarchical clustering.

Morphological distance is defined as

```
Distance = 100 − Similarity
```

No fixed number of clusters is specified.

Instead, the complete hierarchy is displayed, allowing natural morphological groupings to emerge from the classification itself.

This makes the dendrogram an exploratory visualisation rather than a strict taxonomic assignment.