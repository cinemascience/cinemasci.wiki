This Milestone is a release of Cinema Composable Image Set specification, modules, documentation and example workflows to provide a baseline of capability for this format within the Cinema ecosystem.

Since its inception<sup>[1]</sup>, Cinema has included the idea of composable images that could be explored interactively. In particular, the original paper specified interactions in which image elements could be controlled individually (turned on and off), allowing the user greater flexibility in interacting with Cinema databases. This was implemented in the first Cinema release, but was depricated due to a variety of implementation and user feedback issues. Most users are interested in datasets of images that are not composable, so we have concentrated on integrating and implementing those.

However, the composable image is a novel format with many interesting use cases, and in response to user requests, we are releasing this format and related modules.

<table>
<tr><td>
<img src="https://github.com/cinemascience/cinema/blob/master/specs/dietrich/01/extensions/cis/1.0/img/composite.png"></img>
</td></tr>
<tr><td><sub>Diagram of image compositing logic for the Cinema CIS format. Layers contain channels which can be colored interactively. Layers can be composited in different combinations to create interactive images.</sub></td></tr>
</table>



## Completion Criteria

- A description of the CIS format and its application to an example Pantheon workflow
    - **[Cinema CIS specification extension](https://github.com/cinemascience/cinema/blob/master/specs/dietrich/01/extensions/cis/1.0/cis_specification_v1-0.md)**
    - **[Cinema CIS Use cases](https://github.com/cinemascience/cinemasci/blob/compositor/doc/cis/examples.md)**
- Any necessary commits to Cinema and Pantheon repositories
    - **[Cinema CIS modules](https://github.com/cinemascience/cinemasci/blob/compositor/doc/cis/cis.md)**
    - **[Pantheon: Ascent Example](https://github.com/cinemascienceworkflows/2021-04_Miniapp-Ascent/tree/cis-example)**
- Updates to Cinema documentation
    - **[Cinema CIS specification extension](https://github.com/cinemascience/cinema/blob/master/specs/dietrich/01/extensions/cis/1.0/cis_specification_v1-0.md)**    

## Execution Plan

- Design of CIS format
    - **[Cinema CIS specification extension](https://github.com/cinemascience/cinema/blob/master/specs/dietrich/01/extensions/cis/1.0/cis_specification_v1-0.md)**
    - Design of previous specification (provided for completeness). This was superceded by the new format after discussions with the Cinema community.
- Implementation and testing of CIS components
- Release of components
    - **[Cinema CIS modules](https://github.com/cinemascience/cinemasci)** 
- Application of CIS format to an example Pantheon workflow
    - **[Ascent Miniapp Example](https://github.com/cinemascienceworkflows/2021-04_Miniapp-Ascent/tree/cis-example)** 
- Additional artifacts
    - **[ParaView export example](https://github.com/cinemascienceworkflows/2021-05_ParaView-Convert)**

## Integration with other Cinema components

CIS databases can be viewed in Cinema:Explorer, to view all elements in the database.

## Collaborations

- ECP Ascent
    - Working

- ParaView
    - We have collaborated with Kitware to expand the data export capabilities of ParaView so that many data products can be output in Cinema databases. A development branch of ParaView now includes export of float data images in Cinema databases. Our release includes a demonstration workflow that converts the current ParaView output into the CIS data format, and this is included in a test case for the CIS release. We are working with Kitware to determine the best path forward for CIS data format compliance in a future release of ParaView. In the meantime, the conversion script will be available within the CIS release.

- TTK
    - We are working with TTK developers to integrate portions of that capability.


----


<sub>
**1.** J. Ahrens, S. Jourdain, P. O'Leary, J. Patchett, D. H. Rogers and M. Petersen, *An Image-Based Approach to Extreme Scale in Situ Visualization and Analysis* SC '14: Proceedings of the International Conference for High Performance Computing, Networking, Storage and Analysis, 2014, pp. 424-434.
</sub>

