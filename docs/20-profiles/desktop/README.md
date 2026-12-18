# Desktop Application Profile

**Normative status:** Approved 0.9.0 — integrated approval candidate
**Primary scope:** C#/.NET desktop applications on Windows, especially WinForms and WPF

The Desktop Application Profile adds UI, UX, accessibility, lifecycle, packaging and support requirements to the technology-independent Core and the C#/.NET Profile.

## Normative documents

1. [Desktop Profile](DESKTOP-PROFILE.md)
2. [UI Architecture](UI-ARCHITECTURE.md)
3. [User Experience](USER-EXPERIENCE.md)
4. [Application Lifecycle](APPLICATION-LIFECYCLE.md)

## Informative guidance

- [Desktop Reference Baseline](DESKTOP-REFERENCE-BASELINE.md)
- [Windows Forms Guidance](WINDOWS-FORMS-GUIDANCE.md)
- [WPF Guidance](WPF-GUIDANCE.md)
- [Desktop Project Sizing Guide](DESKTOP-PROJECT-SIZING-GUIDE.md)
- [Desktop Quality Level Matrix](DESKTOP-QUALITY-LEVEL-MATRIX.md)
- [Desktop Requirements Index](DESKTOP-REQUIREMENTS-INDEX.md)
- [Historical Desktop Profile Review 0.5.0](DESKTOP-PROFILE-REVIEW-0.5.0.md)
- [Integrated Normative Review 0.9.0](../../40-governance/NORMATIVE-BASELINE-REVIEW-0.9.0.md)

## Screen Design Philosophy

**Informative, technology-independent adoption guidance.** The independent SASD Screen Design Philosophy (SDP) begins with version 0.1, Philosophical Foundation, and is developed iteratively. It is not a new normative profile, and does not replace the Approved desktop UX or architecture requirements.

> Wir wollen die Komplexität beherrschbar machen, nicht die Leistungsfähigkeit reduzieren.  
> We aim to make complexity manageable, not to reduce capability.

For every new graphical desktop application, including small tools and desktop technologies outside the current .NET profile, raise this guidance during project classification and before the first UI design. Human developers and AI-assisted project initialization should explicitly surface it rather than wait for a separate request. Revisit it for material UI changes or demonstrated usability problems in existing applications.

Consider, proportionately to the project:

- a clear primary task, orientation, current state and discoverable next actions;
- dashboards as useful entry points without exposing the entire feature set;
- progressive disclosure and manageable information volume, without merely moving complexity into navigation or configuration;
- consistent controls, keyboard access, accessibility, helpful validation and recovery;
- optional expert views and configurable presentation where useful, with predictable interaction and user control;
- appropriate window and workspace architecture based on actual workflows.

Record relevant decisions, the consulted SDP revision or its unavailability, and open questions briefly in the project brief, requirements, existing architecture notes or review evidence. A short note is sufficient for a small project. Do not prescribe dashboards, expert modes, adaptive interfaces, eye tracking or new architecture components for every project. Research ideas are not established requirements. Existing good interfaces need no blanket redesign; prioritize demonstrated usability problems and appropriate development cycles.

**Reference status:** the independent [SASD Screen Design Philosophy repository](https://github.com/Robin-Goerlach/SASD-Screen-Design-Philosophy) is available. Consult [Foundation 0.1 (English)](https://github.com/Robin-Goerlach/SASD-Screen-Design-Philosophy/blob/6f799a1563ebe137e016ca416c969b3e8a839fbe/PHILOSOPHY.md) or [Foundation 0.1 (Deutsch)](https://github.com/Robin-Goerlach/SASD-Screen-Design-Philosophy/blob/6f799a1563ebe137e016ca416c969b3e8a839fbe/PHILOSOPHY.de.md) as the verified initial bilingual documentation revision (2026-12-18; working draft), or a later explicitly recorded revision. Record the revision consulted; this guidance remains informative and does not establish SDP conformance or new release gates.

This guidance creates no new normative requirement, release blocker, mandatory research tooling, or external runtime dependency. Existing Approved requirements remain authoritative. See [User Experience](USER-EXPERIENCE.md) and [UI Architecture](UI-ARCHITECTURE.md).

## Adoption path

1. Select the Core quality level.
2. Apply the C#/.NET Profile.
3. Document UI technology and supported Windows matrix.
4. Select a proportional project size model.
5. Complete the Desktop adoption checklist.
6. Review UI architecture, UX, accessibility and lifecycle evidence.
7. Run the Desktop profile validator.

## Tooling

```bash
python tooling/validate-desktop-profile.py
python tooling/generate-desktop-requirements-index.py --check
```
