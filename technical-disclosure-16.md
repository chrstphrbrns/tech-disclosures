**Defensive Technical Disclosure**

**Systems and Methods for Automated Generation of Interactive Illustrations for News Articles Using a Constrained Visual Language**

**Publication Date:** 12 Decemberr 2026  
**Disclosure Number:** CB-2026-0016

---

### Field of the Disclosure

This disclosure relates to the automated generation of visual content for news and editorial publications, and more particularly to systems that employ a constrained visual language comprising predefined visual elements—color schemes, patterns, icons, three-dimensional models, layout templates, typographic treatments, and interaction patterns—to generate interactive illustrations from article text through machine-learned or rule-based mapping. The disclosure further relates to systems capable of accumulating and synthesizing illustrative theses across multiple articles to generate composite visual narratives.

### Background

Producing interactive illustrations for news articles—of the kind exemplified by thoroughly designed long-form pieces in publications such as *The New York Times*—currently requires substantial manual effort from designers, developers, illustrators, and data visualization specialists. A single interactive piece may involve custom data visualizations, scroll-driven animations, annotated diagrams, embedded media, and carefully chosen visual motifs that reflect the editorial tone and subject matter of the article. This process is labor-intensive, slow, and difficult to scale across the volume of articles published daily by news organizations.

Existing generative image models can produce illustrations from text prompts, but their outputs are unpredictable in style, inconsistent across articles, prone to factual or contextual errors, and unsuitable for the structured, data-driven, interactive formats that characterize high-quality editorial illustration. Furthermore, existing systems operate on a single-article basis and lack mechanisms for synthesizing visual narratives or data trends across a corpus of multiple articles. There is no existing mechanism that constrains generative output to a controlled visual vocabulary while preserving the ability to produce article-specific, interactive, and editorially appropriate illustrations, or that accumulates and synthesizes illustrative theses from multiple articles into a composite illustration.

There remains a need for a system that can receive a news article as input and automatically produce an interactive illustration whose visual elements are drawn from a predefined, constrained visual language, such that outputs are consistent, predictable, stylistically coherent, and amenable to editorial review. There is a further need for a system that can accumulate and synthesize illustrative theses from multiple articles to produce composite visualizations.

### Summary

A system may receive a news article as input, analyze the article to extract semantic content—including entities, themes, relationships, quantitative data, temporal structure, and narrative arc—and map the extracted content to elements of a constrained visual language (hereinafter “CVL”) to compose and render an interactive illustration. The CVL may comprise a finite, predefined set of visual primitives and interaction patterns, including but not limited to color schemes, color palettes, geometric patterns, textures, icons, pictograms, two-dimensional illustrations, three-dimensional models, scene layouts, camera positions, lighting configurations, typographic styles, annotation styles, data visualization formats, animation curves, scroll-triggered transitions, hover or click interactions, and composite layout templates. The system may select, parameterize, and compose elements from the CVL based on the extracted semantic content and render the result as an interactive illustration suitable for embedding in a web page, mobile application, or other publication medium. Because all visual output is composed from the finite CVL rather than generated freely, the system produces consistent and predictable results across articles and across invocations.

The system may further accumulate and synthesize illustrative theses from multiple articles. The system may extract an illustrative thesis—a core visualizable concept, data trend, or narrative structure—from each processed article, store these theses in a repository, and synthesize them across a corpus to generate a composite interactive illustration representing trends, relationships, or comparative analyses spanning multiple inputs.

### Detailed Description

#### General System

A system may include an article input module that receives news article text or structured content; a semantic analysis module that extracts entities, themes, relationships, data points, temporal references, geographic references, and narrative structure from the article; a CVL repository that stores predefined visual elements and interaction patterns; a mapping module that maps extracted semantic content to CVL elements; a composition module that assembles selected CVL elements into a scene or layout specification; and a rendering module that produces an interactive illustration from the composition specification. The system may further include a thesis accumulation and synthesis module that extracts, stores, and correlates illustrative theses across multiple articles, and an editorial review interface that permits a human editor to inspect, adjust, or override CVL element selections before rendering. Any combination of these modules may be omitted, and the functions may be distributed across local or remote computing resources in any suitable architecture.

#### Constrained Visual Language

The CVL may comprise a finite, predefined set of visual elements and interaction patterns, each specified in sufficient detail to be rendered deterministically or near-deterministically. The CVL may include one or more of the following categories:

- **Color schemes and palettes.** A finite set of named palettes, each defining a primary color, secondary colors, accent colors, background colors, and semantic color mappings (e.g., for positive, negative, neutral, or categorical data). Palettes may be associated with editorial tones, subject categories, or seasonal themes.

- **Patterns and textures.** A library of geometric, organic, or abstract patterns that may be applied as backgrounds, fills, overlays, or decorative elements. Each pattern may accept parameters such as scale, rotation, density, and color mapping.

- **Icons and pictograms.** A library of vector icons or pictograms representing common entities, concepts, and categories encountered in news content, such as geographic features, political institutions, economic indicators, demographic groups, infrastructure, technology, and natural phenomena. Icons may be parameterized by color, size, and style variant.

- **Two-dimensional illustrations and scene elements.** A library of pre-authored or procedurally generated illustration components—such as figures, landscapes, architectural elements, objects, and environmental features—that may be composed into scenes. Components may be parameterized by pose, expression, orientation, scale, color, and arrangement.

- **Three-dimensional models and scenes.** A library of three-dimensional models, materials, lighting setups, and camera configurations. Models may be parameterized by position, rotation, scale, material properties, and animation state. Scenes may include one or more models, a lighting configuration, and a camera path or fixed viewpoint.

- **Typographic treatments.** A set of predefined typographic styles for headlines, annotations, labels, captions, data callouts, and body text, including font families, weights, sizes, spacing, and text effects.

- **Data visualization formats.** A set of predefined chart and visualization types—such as bar charts, line charts, scatter plots, maps, treemaps, network diagrams, timelines, and flow diagrams—each with predefined styling, axis treatments, legend formats, and interaction behaviors. Visualization types may accept structured data as input and render deterministically.

- **Animation and interaction patterns.** A set of predefined animation curves, transition types, scroll-triggered effects, hover states, click behaviors, and interactive controls. Each pattern may specify timing, easing, trigger conditions, and affected elements.

- **Composite layout templates.** A set of predefined page or section layouts that specify the arrangement of visual elements, text, data visualizations, and interactive controls within the illustration. Templates may define regions, grids, scrolling behavior, responsive breakpoints, and element relationships.

The CVL may be extensible—new elements may be added to the repository over time—but at any given invocation, the system composes output only from elements currently in the repository. The CVL may be versioned, and compositions may reference specific CVL versions for reproducibility.

The constrained nature of the CVL ensures that outputs are consistent and predictable. Because the system selects from and parameterizes a finite set of predefined elements rather than generating visual content freely, the output space is bounded, and the same article input will produce the same or substantially similar output across invocations. This consistency is a primary advantage over unconstrained generative image systems, which produce variable, unpredictable outputs for the same input.

#### Article Analysis and Semantic Extraction

The semantic analysis module may process the article text to extract one or more of the following:

- **Named entities**, including people, organizations, geographic locations, institutions, and products.

- **Themes and topics**, classified according to a taxonomy that maps to CVL element categories (e.g., politics, economics, science, health, conflict, environment, culture).

- **Quantitative data**, including statistics, percentages, counts, monetary figures, and time-series references, extracted from text or from associated data sources referenced by the article.

- **Temporal structure**, including dates, durations, sequences of events, and causal or chronological relationships.

- **Geographic references**, including place names, regions, coordinates, and spatial relationships.

- **Relationships and networks**, including connections between entities, hierarchies, and group structures.

- **Narrative arc and structure**, including the article’s division into sections, the progression of argument or events, and key turning points or conclusions.

- **Sentiment or tone indicators**, including language associated with urgency, optimism, conflict, loss, or achievement.

Extraction may be performed by natural language processing models, rule-based parsers, statistical classifiers, large language models, or any combination thereof. The output of the analysis module may be a structured representation—such as a JSON object, graph, or semantic tree—that the mapping module can process.

#### Multi-Article Synthesis and Accumulated Theses

The system may process multiple news articles as a corpus rather than solely as discrete inputs. The semantic analysis module may extract an illustrative thesis—a core visualizable concept, data trend, relationship, or narrative structure—from each article. The system may accumulate these theses over time or process a batch of articles concurrently.

A synthesis module may analyze the accumulated theses to identify shared entities, converging quantitative trends, diverging narratives, temporal evolution of a theme, or comparative structures across the corpus. The mapping module may then map this synthesized semantic content to elements of the CVL to produce a composite interactive illustration. For example, the system may synthesize data points extracted from thirty articles about a regional conflict over a year to generate a single interactive timeline and map visualization. Because the composite illustration is composed from the same CVL as single-article illustrations, the output remains consistent and predictable across both single- and multi-article use cases.

#### Mapping and Composition

The mapping module may map extracted semantic content—whether from a single article or a synthesized multi-article corpus—to CVL elements using rules, learned models, or a combination of both. Mapping may include:

- **Theme-to-palette mapping.** Selecting a color palette based on the article’s or corpus’s primary theme or tone.

- **Entity-to-icon mapping.** Selecting icons or pictograms from the CVL library that correspond to extracted entities.

- **Data-to-visualization mapping.** Selecting a data visualization format from the CVL based on the structure and type of extracted quantitative data. For synthesized theses, this may include selecting formats suited for aggregated or comparative data.

- **Narrative-to-layout mapping.** Selecting a composite layout template based on the article’s or corpus’s structure. For synthesized theses, this may include layouts designed for comparative analysis or longitudinal timelines.

- **Tone-to-treatment mapping.** Selecting typographic treatments, patterns, and animation styles based on the tone of the input or the synthesized thesis.

The composition module may assemble the selected and parameterized CVL elements into a scene or layout specification. The specification may define the spatial arrangement of elements, the layering order, the data bindings for visualizations, the animation timeline, the interaction behaviors, and the responsive behavior of the illustration. The specification may be represented in any suitable format, such as a scene graph, a declarative markup document, or a serialized object structure.

#### Interactive Output Generation

The rendering module may produce an interactive illustration from the composition specification. The illustration may include one or more of the following interactive features:

- **Scroll-driven animation.** Elements may appear, move, transform, or reveal data as the reader scrolls through the article or illustration.

- **Hover interactions.** Elements may display additional information, annotations, or visual changes when the reader hovers over them.

- **Click or tap interactions.** Elements may expand, navigate, filter, or reveal additional detail when activated.

- **Data exploration.** Data visualizations may permit the reader to filter, zoom, highlight, or inspect individual data points.

- **Three-dimensional scene navigation.** Three-dimensional scenes may permit the reader to rotate, pan, zoom, or move through the scene.

- **Temporal scrubbing.** Timeline-based illustrations may permit the reader to move forward and backward through time, with the visualization updating accordingly.

- **Responsive layout.** The illustration may adapt its layout, element sizing, and interaction behavior based on the reader’s device, screen size, or orientation.

The rendered illustration may be embedded in the article’s web page, delivered as a standalone interactive module, or exported in any suitable format. Rendering may use web technologies (HTML, CSS, JavaScript, WebGL, SVG, Canvas), native application frameworks, or any equivalent rendering platform.

#### Consistency and Predictability

A primary advantage of the CVL-based approach is that it produces consistent and predictable outputs. Because every visual element in the output is drawn from a finite, predefined repository, the system cannot produce arbitrary or unexpected visual content. The same input, processed with the same CVL version and the same mapping configuration, will produce the same or substantially similar output. This consistency extends across multiple dimensions:

- **Cross-article consistency.** Articles on similar topics will receive illustrations with similar visual treatments, because the theme-to-palette and theme-to-layout mappings are deterministic or near-deterministic.

- **Within-publication consistency.** All illustrations produced by the system for a given publication will share a coherent visual identity, because they are composed from the same CVL repository.

- **Reproducibility.** A given composition specification can be re-rendered at any time with the same result, because the CVL elements are deterministic.

- **Editorial control.** Editors can review and adjust the CVL repository to control the visual vocabulary available to the system, ensuring that outputs conform to editorial standards without needing to review each individual output in full.

- **Predictable variation.** When the system introduces variation—for example, by parameterizing a CVL element differently for different articles—the variation is bounded by the parameters of the element, not by unconstrained generation. Editors can predict the range of possible outputs for a given element.

This consistency and predictability is a distinguishing feature of the system compared to unconstrained generative image models, which may produce visually striking but stylistically inconsistent, factually unreliable, or editorially inappropriate outputs.

#### Context Binding and Refresh

The system may bind to a specific article, article draft, or corpus and re-analyze or re-compose the illustration when the input is updated. If the article text changes, the semantic analysis module may re-extract content, and the mapping module may update CVL element selections accordingly. The system may preserve elements that are unaffected by the change and update only those elements whose mappings have changed. The system may track a history of composition specifications for a given input, permitting comparison or rollback.

#### Multi-Article and Publication-Level Configuration

The system may be configured at the publication level with a CVL repository specific to a publication. Multiple publications may share some CVL elements while differing in others. The system may support per-publication mapping rules, palette assignments, layout preferences, and interaction defaults. The system may also support per-article overrides, in which an editor manually selects or adjusts specific CVL elements for a particular article.

#### Non-Limiting Implementation Details and Variations

Any steps, components, or features described herein may be omitted, combined, reordered, or replaced with equivalent functionality. Semantic analysis may be performed by any suitable NLP system, including rule-based systems, statistical models, neural networks, or large language models. Mapping may be performed by rules, learned models, or a combination. The CVL may include any types of visual elements not explicitly listed herein. Rendering may target any platform or framework. The system may operate in batch mode, processing multiple articles, or in interactive mode, processing a single article with editorial feedback. The system may produce static illustrations, interactive illustrations, or both. The system may produce illustrations in real time as an article is being drafted, or after an article is finalized. The CVL may be curated by human designers, generated procedurally, or derived from analysis of existing editorial illustrations. The system may support multiple CVL versions simultaneously and may select a version based on publication, article category, publication date, or editorial preference. Any combination or omission of these features is within the scope of the disclosure.

#### Illustrative Examples (Non-Limiting)

In one example, a news organization publishes an article about a regional drought affecting agricultural production. The system receives the article text and extracts entities including geographic regions, crop types, and government agencies; quantitative data including rainfall deficits and crop yield figures; temporal references spanning several months; and a tone of concern. The mapping module selects a muted earth-tone palette from the CVL, maps the geographic regions to a map visualization template, maps the rainfall data to a time-series chart template, selects agricultural icons from the CVL icon library, and selects a scroll-driven layout template that progresses through the timeline. The composition module assembles these elements into a specification, and the rendering module produces an interactive illustration in which the reader scrolls through the drought timeline, sees the map update with affected regions, views rainfall charts that animate as they come into view, and encounters annotated icons representing crop impacts. Because all elements are drawn from the CVL, the illustration is stylistically consistent with other illustrations produced by the system for the same publication.

In another example, a news organization publishes an article about a legislative vote. The system extracts entities including legislators and parties, a vote tally, and a temporal reference to the vote date. The mapping module selects a palette associated with political coverage, maps the vote tally to a bar chart visualization template, maps the legislators to portrait icons or pictograms from the CVL, and selects a layout template that presents the vote result as a focal element with scroll-driven annotations explaining the context. The rendering module produces an interactive illustration in which the reader sees the vote tally visualized, can hover over individual legislators for additional information, and scrolls through contextual annotations. The same article, processed on a different date with the same CVL version, produces the same illustration.

In a further example, a news organization wishes to illustrate the evolving narrative around a specific policy debate over several weeks. The system ingests multiple articles published on the topic. The semantic analysis module extracts the core arguments and data points from each article. A synthesis module accumulates these illustrative theses and identifies the shifting emphasis over time. The mapping module selects a timeline layout from the CVL, maps the evolving arguments to annotation nodes, and maps the data points to a composite chart visualization. The rendering module produces an interactive illustration that synthesizes the coverage from the multiple articles into a single cohesive visual narrative, allowing the reader to scroll through the evolution of the debate.

In a still further example, a news organization publishes an article about a scientific discovery involving a molecular structure. The system extracts the molecular structure description and maps it to a three-dimensional model from the CVL model library. The mapping module selects a lighting configuration and camera path from the CVL, and the rendering module produces an interactive three-dimensional scene in which the reader can rotate and inspect the model, with scroll-driven annotations explaining key features. The three-dimensional model is drawn from the predefined CVL repository, ensuring that the visual representation is consistent with other scientific illustrations produced by the system.

#### Advantages

The described system reduces the manual labor required to produce interactive illustrations for news articles, enables consistent visual identity across a publication’s illustrations, produces predictable and reproducible outputs, permits editorial control over the visual vocabulary, scales to the volume of articles published daily, and produces interactive illustrations of a quality and complexity comparable to manually designed editorial pieces. The ability to accumulate and synthesize illustrative theses from multiple articles further enables the automated generation of composite visual narratives and trend analyses that would be prohibitively labor-intensive to produce manually.

### Novel Aspects Dedicated to the Public

The following subject matter is dedicated to the public domain and is intended to serve as prior art against any later attempt to patent it:

- A system that receives a news article as input and automatically generates an interactive illustration by mapping extracted semantic content to elements of a constrained visual language, including all combinations, sub-combinations, independent practice of individual features, and obvious variations, including systems in which one or more steps are omitted.

- A constrained visual language comprising a finite, predefined repository of visual elements—including color schemes, patterns, icons, pictograms, two-dimensional illustrations, three-dimensional models, typographic treatments, data visualization formats, animation curves, interaction patterns, and composite layout templates—used to compose interactive illustrations, including any subset or superset of these element types.

- Mapping extracted semantic content—entities, themes, quantitative data, temporal structure, geographic references, relationships, narrative arc, and tone—to elements of a constrained visual language using rules, learned models, or a combination.

- Accumulating and synthesizing illustrative theses from multiple articles to generate a composite interactive illustration, including identifying thematic clusters, converging data trends, diverging narratives, or temporal evolution across a corpus of inputs.

- Composition of selected and parameterized CVL elements into a scene or layout specification that defines spatial arrangement, layering, data bindings, animation timeline, interaction behaviors, and responsive behavior.

- Rendering of a composition specification as an interactive illustration with scroll-driven animation, hover interactions, click or tap interactions, data exploration, three-dimensional scene navigation, temporal scrubbing, and responsive layout, including any subset of these interaction types.

- The use of a constrained visual language to produce consistent, predictable, and reproducible outputs across articles and invocations, including cross-article consistency, within-publication consistency, reproducibility, editorial control, and predictable variation.

- Context binding and refresh, in which the system re-analyzes and re-composes an illustration when the associated article or corpus is updated, preserving unaffected elements and updating only changed mappings.

- Multi-article and publication-level configuration, including per-publication CVL repositories, per-publication mapping rules, and per-article overrides.

- Versioning of the constrained visual language, including referencing specific CVL versions in composition specifications for reproducibility and supporting multiple CVL versions simultaneously.

- An editorial review interface that permits inspection, adjustment, or override of CVL element selections before rendering.

- Any combination or omission of the foregoing features.

---

*This disclosure is published solely to establish prior art and to dedicate the described systems, methods, and concepts to the public domain. It is not a patent application. No patent rights are claimed. All described subject matter is dedicated to the public.*
