# HCAToolkit

HCAToolkit is an umbrella for related creative and technical work centered on making complex information more explicit, organized, and usable. Its projects include structured tools and reusable systems for creative and technical concerns, including deterministic validation. Calculogic is a major system within this broader body of work, not another name for HCAToolkit as a whole.

## From Creative Systems to Software

The work developed through overlapping threads rather than a sequence of projects replacing one another. Long-running character, story, worldbuilding, relationship, ability, and rules documentation established an early practice of externalizing complex creative systems. Psychology and personality research became increasingly structured alongside this work, extending into assessments, questions, scoring, reusable logic, and executable prototypes.

H-CAT (Holistic Character Assessment Toolkit) grew from efforts to make character psychology, narrative history, creative decisions, forms, quizzes, research, and related creator tools more explicit and usable. HCAToolkit takes its name from this earlier project but represents the broader body of creative and technical work that developed alongside it.

H-CAT's website and community-tool experiments moved from Wix to WordPress and plugins as the requirements became more complex. When the needed forms, calculations, linked information, and reusable logic no longer fit cleanly within those tools, Calculogic emerged as generalized reusable tooling. Repository-based work led to the current React implementation, while clearer terminology, architecture, ownership boundaries, and conventions made deterministic validation a distinct concern. The Validator subsequently grew into a modular suite and was extracted for independent ownership and reuse.

## Current Software Projects

### [Calculogic React App](https://github.com/HCAToolkit/Calculogic_React_App)

The current React, TypeScript, and Vite implementation of Calculogic. It is the application host in which the Validator originally developed and provides a real consumer and integration context for standalone Validator development.

### [Calculogic Validator](https://github.com/HCAToolkit/calculogic-validator)

The standalone repository is the current authoritative source for the Calculogic Validator: a modular validation suite that grew from the need to make Calculogic's written conventions deterministic and inspectable. Its extraction gives the Validator independent ownership and enables reuse by consumers such as the React app.

### [Calculogic MotionLab](https://github.com/HCAToolkit/calculogic-motionlab)

A real-time perception, motion capture, and spatial reasoning application initially developed for VTubing. It currently uses MediaPipe Holistic for webcam-based perception, with local recording, replay, hand reconstruction, and finger tracking output to Warudo. The repository also publishes interactive artist construction laboratories and a spatial construction research gallery as static web pages; these run in the browser and need no camera or motion capture setup.

Its broader research explores how existing tracking technologies can be supplemented through anatomical construction, geometric relationships, calibrated proportions, and semantic spatial reasoning. Potential applications include motion and pose capture, physical interaction detection, avatar retargeting, and reusable artistic reference tools.

The aim is to identify and synthesize complementary approaches while preserving existing solutions that already work well.

### [Calculogic Report Capture](https://github.com/HCAToolkit/calculogic-report-capture)

A small standalone command-line utility that runs a command, streams its output, and saves it to a timestamped report file. It was extracted from the Validator's tooling because it has no dependency on the Validator and serves more than one consumer.

## Research and Earlier Work

### [Calculogic Living Document](https://github.com/HCAToolkit/Calculogic-Living-Document)

Living documents for Calculogic's engine, builder interface, database, plugins and adapters, documentation and search, and the Validator. They hold evolving ideas, conceptual models and design notes, as described under AI-Assisted Development below; an idea appearing there is not necessarily an active direction or an implemented feature.

### [Calculogic WordPress Plugin](https://github.com/HCAToolkit/Calculogic-Wordpress-Plugin)

The earlier planning for Calculogic as a WordPress form and quiz builder plugin. It records the direction Calculogic took before the requirements outgrew WordPress and work moved to the current React implementation.

Each project repository owns its implementation details, installation guidance, architecture, workflows, contracts, specifications, and detailed history. This profile provides organization-level context and routes readers to the current project documentation.

## Experimental Resources for Artists and Creators

Some of this research explores the relationships between artistic construction, mathematics, anatomy and spatial reasoning. It tries to make some of the intuitive reasoning artists use more explicit, inspectable and adaptable, and to see where it can supplement existing technology rather than replace it.

### Anatomical construction and spatial reasoning

Developed alongside MotionLab, these diagrams and interactive demonstrations explore:

- anatomical proportions and head construction (facial thirds, Loomis-style side planes, proportional guides)
- three-dimensional forms and how they appear when projected, including perspective and foreshortening
- internal coordinate axes and the surface centerlines that curve around a form
- anatomical boundaries and contact zones
- translating proportions between a real body and a stylized character

They inform motion capture development, but they can also be explored on their own as artistic references.

### Explore online

These run in the browser, with nothing to install and no camera needed.

- [Calculogic MotionLab](https://hcatoolkit.github.io/calculogic-motionlab/): a directory of the laboratories and research below, with what each offers and its current development status.
- [Artist Construction Laboratory](https://hcatoolkit.github.io/calculogic-motionlab/artist-tutorial/): a guided, step-by-step course for building and customizing a character from simple shapes, proportions, anatomical references and contours, with SVG and JSON export.
- [Head & Facial Construction](https://hcatoolkit.github.io/calculogic-motionlab/artist-tutorial/head.html): cranial geometry, facial proportions, face shapes and adjustable features.
- [Body & Limb Construction](https://hcatoolkit.github.io/calculogic-motionlab/artist-tutorial/body.html): whole-body proportions, skeletal references, regional masses and connecting contours, comparing naturalistic, stylized and developmental proportions.
- [Spatial Construction Research Gallery](https://hcatoolkit.github.io/calculogic-motionlab/gallery.html): illustrated experiments on how forms occupy space, rotate, overlap and relate to one another.

Drawings and character files made in the laboratories may be used freely, including in commercial work; the course's licensing terms are linked from each laboratory.

Source and research documentation:

- [Anatomical construction research](https://github.com/HCAToolkit/calculogic-motionlab/tree/main/docs/diagrams/anatomical-construction-research): source for the laboratories and the gallery, with the research figures
- [Anatomical spatial reasoning diagrams](https://github.com/HCAToolkit/calculogic-motionlab/tree/main/docs/diagrams/anatomical-spatial-reasoning)

These resources are experimental and evolving. They are meant for exploration and learning, not as universally accurate anatomical rules.

## AI-Assisted Development

AI tools are used throughout HCAToolkit's research, design, writing, development, and review, but direction and decisions remain mine. I establish the vision for each project, explore and evaluate design options, determine priorities, and decide which changes are ultimately accepted.

AI assists with the reasoning behind that work: discussing ideas, examining alternatives, challenging assumptions, developing explanations, and refining technical approaches before anything is built. It also helps write, organize, and revise the living documents that support ongoing work across these projects.

These documents bring together evolving ideas, conceptual models, and research, alongside more developed design notes and specifications. They are not exhaustive change logs. They retain ideas that remain relevant, might become useful later, or are still uncertain; ideas that have been definitively abandoned are removed rather than kept as a historical record.

An idea appearing in a living document is not necessarily an active direction, an approved decision, or an implemented feature.

Written explanations are also complemented by visual representations, mathematical models, and interactive demonstrations where they help make a concept more concrete. Simplifying an idea into another representation can reveal missing relationships, implicit assumptions, ambiguities, and inconsistencies that might otherwise remain unnoticed.

These representations are part of the reasoning and refinement process, not merely presentation material. Where useful, they can also become reusable resources for documentation, research, education, artistic reference, and public demonstrations.

To help AI agents work in line with that intent, I write instructions that describe my preferred approaches to reasoning, prioritization, and problem-solving before an agent begins work in a given document or repository. These address things like how I weigh return on investment, how I want ideas developed and assessed, and how to avoid unnecessary complexity. The aim is fidelity to my intent and approach, not a fixed sequence of commands to execute.

This guidance exists in layers. Some instructions are shared across all agents, while others are agent-specific, accounting for differences in tools and environments.

Repository-level files address a given project's conventions, architecture, structure, ownership boundaries, and development practices. Following this guidance does not guarantee that an agent's work is correct; it is still reviewed like everything else described here.

Concepts developed this way can inform scoped GitHub issues and implementation tasks. From there, AI agents assist with coding, testing, documentation, and review, and the results are evaluated through pull requests and recorded verification rather than taken on faith.

Different projects don't necessarily follow an identical process. In some cases, multiple AI agents independently review one another's work, identifying problems or proposing corrections. This adds a review opportunity; it does not replace human oversight.

Across all of this, responsibility for what gets accepted, deferred, rejected, or merged remains mine. AI participates in the process; it does not own the outcome.
