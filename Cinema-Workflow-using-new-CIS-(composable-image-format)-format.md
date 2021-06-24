This Milestone is a release of Cinema Composable Image Set specification, modules, documentation and example workflows to provide a baseline of capability for this format within the Cinema ecosystem.

Since its inception<sup>[1]</sup>, Cinema has included the idea of composable images that could be explored interactively. In particular, the original paper specified interactions in which image elements could be controlled individually (turned on and off), allowing the user greater flexibility in interacting with Cinema databases. 

The composable image is a novel format with many interesting [use cases](https://github.com/cinemascience/cinemasci/blob/master/doc/cis/cis.md), involving both rendering and data analysis. As shown in Fig 1 below, images can be interactively colored (using any colormap), composited (to sturn elements on and off), and rendered with an approximate lighting model (such as a shadow map). The images can be viewed in a variety of ways, as shown in Fig 2.

<img src="img/capability_figure.png"></img>

<img src="img/viewer_figure.png"></img>

## Completion Criteria

- A description of the CIS format and its application to an example Pantheon workflow
    - **[Cinema CIS specification extension](https://github.com/cinemascience/cinema/blob/master/specs/dietrich/01/extensions/cis/1.0/cis_specification_v1-0.md)**
    - **[Pantheon: Ascent Workflow](https://github.com/cinemascienceworkflows/2021-04_Miniapp-Ascent/tree/cis-example)**
- Any necessary commits to Cinema and Pantheon repositories
    - **[Cinema CIS modules](https://github.com/cinemascience/cinemasci/blob/master/doc/cis/modules.md)**
    - **[Pantheon: Ascent Workflow](https://github.com/cinemascienceworkflows/2021-04_Miniapp-Ascent/tree/cis-example)**
- Updates to Cinema documentation
    - **[Cinema CIS specification extension](https://github.com/cinemascience/cinema/blob/master/specs/dietrich/01/extensions/cis/1.0/cis_specification_v1-0.md)**    
    - **[Cinema CIS Use cases](https://github.com/cinemascience/cinemasci/blob/master/doc/cis/cis.md)**

## Execution Plan

- Design of CIS format
    - **[Cinema CIS specification extension](https://github.com/cinemascience/cinema/blob/master/specs/dietrich/01/extensions/cis/1.0/cis_specification_v1-0.md)**
    - Design of previous specification (provided for completeness). This was superceded by the new format after discussions with the Cinema community.
- Implementation and testing of CIS components
- Release of components
    - **[Cinema CIS modules](https://github.com/cinemascience/cinemasci/blob/master/doc/cis/modules.md)** 
- Application of CIS format to an example Pantheon workflow
    - **[Pantheon Ascent Workflow](https://github.com/cinemascienceworkflows/2021-04_Miniapp-Ascent/tree/cis-example)** 
- Additional artifacts
    - **[ParaView export example](https://github.com/cinemascienceworkflows/2021-05_ParaView-Convert)**

----


<sub>
1. J. Ahrens, S. Jourdain, P. O'Leary, J. Patchett, D. H. Rogers and M. Petersen, *An Image-Based Approach to Extreme Scale in Situ Visualization and Analysis* SC '14: Proceedings of the International Conference for High Performance Computing, Networking, Storage and Analysis, 2014, pp. 424-434.
2. Data courtesy of Sadé Garcia, Michael Sukop, Florida International University; Kevin Cunningham, United States Geological Survey.
</sub>

