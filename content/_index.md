---
# Leave the homepage title empty to use the site title
title: ''
date: 2022-10-24
type: landing

sections:
  - block: about.biography
    id: about
    content:
      title: Biography
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
  - block: markdown
    id: news
    content:
      title: News
      text: |-
        - **Dec 2026** — Our paper [LightMTP: Lightweight Latent Multi-Token Prediction](publication/lightmtp/) was accepted to **ICLR 2027**. I'm looking forward to presenting it back in the Bay Area, where this collaboration began during my research stay at Stanford.
        - **Jan 2026** — From February to May I will be visiting Monica Lam's group at Stanford. Looking forward to new collaborations and connections!
        - **Dec 2025** — Happy to share that [*Iterative Reranking as a Compute-Scaling Method for LLM-Based Rankers*](publication/iterative-reranking/) was accepted to ECIR 2026's industry track. The work was part of my internship project at Amazon.
    design:
      columns: '2'
  - block: collection
    id: publications
    content:
      title: Recent Publications
      text: ''
      filters:
        folders:
          - publication
        exclude_featured: false
    design:
      columns: '2'
      view: citation
  - block: contact
    id: contact
    content:
      title: Contact
      subtitle:
      text: |-
        Please reach out via email.
      # Contact (add or remove contact options as necessary)
      email: tamaraczinczoll@gmail.com
      address:
        street: 'HPI, Prof.-Dr.-Helmert-Str. 2-3'
        city: Potsdam
        postcode: '14482'
        country: Germany
        country_code: DE
      directions: H-2.15
      # Choose a map provider in `params.yaml` to show a map from these coordinates
      contact_links:
        - icon: linkedin
          icon_pack: fab
          name: Connect
          link: 'https://www.linkedin.com/in/t-czinczoll/'
      # Automatically link email and phone or display as text?
      autolink: true
      
    design:
      columns: '2'
---
