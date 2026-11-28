---
title: Research
summary: My research interests and current projects
date: 2025-10-06
type: landing

# turn off auto UI that can inject lists
show_related: false
backlinks: false
share: false

sections:
  - block: markdown
    content:
      title: Research Interests
      text: |
        - **Scientific Machine Learning**: Physics-informed operator learning
        - **Model Order Reduction**: Reduced basis methods and low-dimensional approximation
        - **Numerical PDEs**: Numerical methods for partial differential equations
    design:
      columns: '1'
      view: compact
      spacing:
        padding: ['20px', '0', '20px', '0']

  - block: collection
    id: projects
    content:
      title: Recent Projects
      text: ""
      page_type: project            # <- only projects
      count: 5
      filters:
        folders: ["project"]        # <- only from /content/project
        featured_only: false
        exclude_drafts: true
    design:
      columns: '2'
      view: card

  - block: collection
    id: publications
    content:
      title: Recent Publications
      text: ""
      page_type: publication
      count: 5
      filters:
        folders:
          - publication
        featured_only: false
        exclude_featured: false
        exclude_future: false
        exclude_past: false
        exclude_drafts: true
    design:
      columns: '2'
      view: card

  - block: markdown
    id: previous-research
    content:
      title: Previous Research Experience
      text: |-
        ### Gravitational Radiation from Hierarchical Triple Black Hole Systems
        *Peking University · Aug. 2022–June 2023 · Advisor: Prof. Xian Chen*

        Computed gravitational waveforms for a stellar-mass binary orbiting a supermassive black hole and studied modulation from Doppler shifts, gravitational lensing, and relativistic beaming.

        ### Perturbative Modeling of Test Particle–Neutron Star Systems
        *University of Guelph · May 2021–June 2022 · Advisor: Prof. Huan Yang*

        Derived metric perturbation equations and computed gravitational waveforms and energy fluxes to study the effects of neutron star deformation.
    design:
      columns: '1'

---