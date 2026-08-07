# Grammar Review Obsidian Plugin PRD

## 1. Product Overview

Grammar Review is an Obsidian plugin that provides AI-powered English
writing review and polishing.

The plugin focuses on two independent functions:

1.  Grammar Review
2.  Polish

The plugin uses user-configured AI APIs. The user provides their own API
key and model configuration.

Supported providers:

-   OpenAI API
-   Anthropic API
-   OpenAI-compatible APIs (for example DeepSeek)

The first version focuses on English only.

------------------------------------------------------------------------

# 2. Design Principles

## Minimal UI

The plugin follows Obsidian's philosophy:

-   No unnecessary options
-   No complicated workflows
-   User controls when AI runs

The plugin does not perform real-time checking.

The user manually starts analysis.

------------------------------------------------------------------------

# 3. Workspace Layout

Obsidian layout:

-   Left ribbon: plugin entry icon
-   Middle panel: original document
-   Right panel: plugin interface

The original document always remains in the middle panel.

The right panel contains either:

-   Grammar Review interface
-   Polish interface

------------------------------------------------------------------------

# 4. Grammar Review

## Purpose

Review the document and identify:

-   Errors that should be corrected
-   Suggestions that improve naturalness

The goal is to make the document ready for publication.

------------------------------------------------------------------------

## User Flow

1.  User clicks the ribbon icon.
2.  Right panel opens.
3.  User optionally selects text.
4.  User clicks Review.
5.  AI analyses the content.

Checking scope:

-   If text is selected, review the selected text.
-   If no text is selected, review the entire document.

------------------------------------------------------------------------

# 5. Grammar Review Categories

## Errors (red)

Includes:

-   Spelling mistakes
-   Grammar mistakes
-   Tense errors
-   Article errors
-   Preposition errors
-   Subject-verb agreement
-   Verb form errors
-   Sentence structure problems
-   Punctuation mistakes
-   Capitalisation mistakes
-   Incorrect word usage
-   Incorrect collocations

## Suggestions (yellow)

Includes:

-   Unnatural expressions
-   Awkward phrasing
-   Better collocations
-   Redundant wording
-   Vocabulary improvement
-   Tone improvement

------------------------------------------------------------------------

# 6. Review UI

Right panel:

    Grammar Review

    12 Errors
    8 Suggestions

    All | Errors | Suggestions

    [Card]
    [Card]
    [Card]

    Accept all

------------------------------------------------------------------------

# 7. Review Card Design

Cards should be minimal.

Example:

    made me felt
    → made me feel

    make + object + base verb

Avoid unnecessary labels such as:

-   Original:
-   Correction:
-   Reason:

The explanation should directly follow the correction.

The explanation language is configurable in settings:

-   English
-   Chinese
-   Custom

------------------------------------------------------------------------

# 8. Text Highlighting

Errors:

-   Red transparent highlight
-   Red underline

Suggestions:

-   Yellow transparent highlight
-   Yellow underline

Interaction:

-   Clicking highlighted text focuses the related card.
-   Clicking a card highlights the related text position.

The plugin may display a connection line between the text and card.

------------------------------------------------------------------------

# 9. Accept and Ignore

## Accept

-   Directly modifies the markdown document.
-   Removes the highlight.
-   Marks the issue as processed.

## Ignore

-   Keeps original text.
-   Removes the current highlight.

After processing, the document appears normal.

However, processed issues remain accessible from the current review
session.

Clicking a processed card can temporarily display its original location
again.

------------------------------------------------------------------------

# 10. Batch Action

Support:

    Accept all

The action applies to currently visible issues.

------------------------------------------------------------------------

# 11. Polish

## Purpose

Provide rewritten versions of the document.

Polish does not modify the original document.

Polish is independent from Grammar Review.

------------------------------------------------------------------------

# 12. Polish UI

Right panel:

    Polish

    Style:

    Casual
    Natural
    Formal
    Academic

    [Polish]

------------------------------------------------------------------------

# 13. Polish Result Display

The polished content appears entirely inside the right panel.

The middle panel continues showing the original document.

The right panel displays the generated version with normal margins.

No diff view is required.

------------------------------------------------------------------------

# 14. Multiple Polish Versions

Each generated style is preserved.

Example:

    [Casual] [Natural] [Formal] [Academic]

Each tab contains a complete polished version.

The user can switch between versions.

Only the selected version is displayed.

------------------------------------------------------------------------

# 15. Polish Actions

Available:

-   Copy

Not available:

-   Replace document
-   Modify original document
-   Diff comparison

------------------------------------------------------------------------

# 16. AI Level Assessment

Users do not manually provide English level.

The AI internally evaluates:

-   Current writing level
-   Vocabulary complexity
-   Grammar ability

The result is used to control polishing difficulty.

Polish should improve the writing while maintaining a level close to the
user's ability.

------------------------------------------------------------------------

# 17. Mistake Collection

Users can manually save an error into a mistake collection.

Format:

Obsidian callout.

Example:

``` markdown
> [!example] make + object + verb
>
> ❌ made me felt frustrated
>
> ✅ made me feel frustrated
>
> make + object + base verb
```

No source or date information is required.

------------------------------------------------------------------------

# 18. AI Architecture

The AI response must use structured JSON.

Review pipeline:

1.  Grammar error detection
2.  Naturalness and style review
3.  Final proofreading pass

The system should prioritize avoiding missed basic errors.

------------------------------------------------------------------------

# 19. API Settings

Settings include:

-   Provider
-   API key
-   Base URL (for compatible APIs)
-   Model

Examples:

-   OpenAI
-   Anthropic
-   DeepSeek through OpenAI-compatible API

------------------------------------------------------------------------

# 20. Technical Architecture

Main modules:

1.  Obsidian plugin core
2.  Settings module
3.  AI provider layer
4.  Review engine
5.  CodeMirror text decoration
6.  Review sidebar UI
7.  Polish sidebar UI
8.  Mistake collection storage

------------------------------------------------------------------------

# 21. Development Priority

## Phase 1

-   Plugin skeleton
-   Settings
-   API connection
-   Grammar Review
-   Basic cards
-   Accept / Ignore
-   Highlighting

## Phase 2

-   Polish
-   Multiple style tabs
-   Mistake collection

## Phase 3

-   Advanced linking
-   Learning features
-   Error pattern analysis
