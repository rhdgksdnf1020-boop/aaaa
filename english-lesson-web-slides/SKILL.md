---
name: english-lesson-web-slides
description: Create or revise interactive web slide lessons from English textbook PDFs and presentation references, including translations, concept explanations, practice questions, visual styling, animation, and downloadable bundles.
---

# English Lesson Web Slides

Turn the user's textbook and reference materials into a coherent, teachable web slide deck. Follow the requested lesson scope, visual direction, slide count, and effect intensity. Treat any prior deck as a useful editable starting point when it exists.

## Workflow

1. **Locate and inspect the inputs.** Use paths provided by the user first. Identify which material defines the lesson content and which is a style/reference deck. Inspect the relevant textbook pages and existing slide files before drafting; don't guess textbook wording or claim to translate pages you have not inspected. If an input path is unavailable, check the active workspace and report the missing item while progressing with available materials.
2. **Plan the lesson.** Build a short sequence with a clear opening, learner activation, content, guided practice, and a closing/application activity. Match the requested coverage: for a lesson supplement, combine relevant reading/translation, vocabulary or concept explanation, and exercises with answers or reveal interactions. Use a cut/slide count the user asks for; when asked for around ten cuts, target ten total sections including the cover.
3. **Build the web deck.** Prefer a self-contained HTML deck with local assets in a sibling folder. Reuse an existing deck's working navigation and interactions if practical. Keep Korean explanatory text readable on a classroom screen, preserve source meaning, and make answer-reveal and other controls functional. Use supplied references to guide visual style. Don't impose a cosmic theme, imagery, or any other preference unless the user requests it or the reference clearly supports it.
4. **Tune motion deliberately.** Effects should be visibly triggered on slide changes and key objects, while keeping text readable and controls usable. Match the user's requested intensity; if they ask to soften effects, shorten transitions, reduce object travel/scale/opacity, and keep a restrained accent effect so motion remains perceptible. Avoid relying only on background animation. Respect reduced-motion preferences where the implementation supports them.
5. **Make the deliverable portable.** Keep required local images and other assets together, and create a ZIP containing the HTML and its asset folder so it opens after extraction. Keep the editable HTML available separately. Use clear filenames that include the lesson and requested version/cut count.
6. **Review the artifact.** Confirm the HTML exists, the intended number of slide sections is present, local asset paths resolve within the bundle, and the navigation/interactive controls correspond to the authored slides. If a browser preview is available, inspect representative opening, content, interaction, and closing slides for overflow or unreadable contrast. Do not add or run test suites unless the user asks; basic artifact checks and visual review are part of producing the requested deliverable.
7. **Report clearly.** Give direct links to the HTML and ZIP, summarize the included lesson components and notable interaction/effect choices, and state any source or preview limitation that remains.

## Content and source handling

- Preserve distinctions between textbook content, classroom paraphrase, and added exercises. Label teacher-created explanations or questions when that helps avoid presenting them as textbook quotations.
- Keep translations aligned to the inspected source and organize them into manageable chunks. Include page/section references when available.
- For exercises, provide answer reveal or feedback when it adds teaching value; don't leave controls decorative.
- Preserve image/source credits already present in a reference deck and add credits for externally sourced assets. Prefer user-provided assets or clearly licensed/publicly usable sources.
- Keep user-specified visual constraints from the current conversation (for example no people, no arrows, or a particular closing light effect) when revising an existing deck. Don't generalize one deck's style constraints into unrelated future decks.

## Output conventions

- Save outputs in the active project/workspace unless the user gives another location.
- Bundle the HTML and its relative asset directory together. Avoid absolute local file paths in HTML asset references.
- If the user asks for a compressed deck, condense the structure and content instead of only hiding slides. Preserve lesson progression and the essentials needed to teach from it.
