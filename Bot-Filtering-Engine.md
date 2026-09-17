<!-- Cubic wiki source=rmems/operation-prometheus export=rmems-operation-prometheus-wiki-v1.md page=page-home+siblings mirrored_by=Grok Build: Grok 4.5 (high) date=2026-09-16 -->

# Bot Filtering Engine

The Bot Filtering Engine is a core component of the Operation Prometheus normalization pipeline. Its primary purpose is to distinguish between automated "noise" (e.g., CI status updates, dependency bots, boilerplate descriptions) and high-signal engineering reviews. By stripping automated content and excluding bot users, the engine ensures that the resulting trajectory datasets focus on human reasoning and actionable technical feedback.

The engine operates on two levels: user-level exclusion based on login patterns and content-level stripping of markdown boilerplate using regex-based pattern matching.

## Architecture and Data Flow

The Bot Filtering Engine is integrated into the normalization process, specifically within the `normalize_record` function. It processes raw GitHub data—including PR bodies, issue comments, and review comments—before they are included in the final schema-compliant JSONL trajectory.

```mermaid
flowchart TD
    RawData[Raw PR Record] --> UserFilter{is_bot_user?}
    UserFilter -->|Yes| Exclude[Exclude from Signals]
    UserFilter -->|No| ContentStrip[strip_bot_boilerplate]
    
    ContentStrip --> MarkerCheck{Boilerplate Markers}
    MarkerCheck -->|Regex Match| RegexStrip[Remove Blocks]
    MarkerCheck -->|Keyword Match| Cutoff[Truncate at Marker]
    
    RegexStrip --> FinalText[Cleaned Markdown]
    Cutoff --> FinalText
    
    FinalText --> Trajectory[Schema Trajectory]
```
The diagram shows the logic flow where users are first evaluated for bot status, followed by a multi-stage markdown cleaning process.
Sources: [scripts/lib/bots.py:100-137](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L100-L137), [scripts/lib/normalize.py:643-690](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L643-L690)

## User-Level Filtering

The function `is_bot_user` determines if a GitHub account should be excluded from `review_signals`. It uses a combination of explicit login markers and an engineering allowlist to ensure that helpful AI assistants are preserved while noise-heavy automation is removed.

### Identification Logic
- **Login Substrings:** The system checks for known bot substrings such as `[bot]`, `dependabot`, `renovate`, and `github-actions`.
- **User Type:** If the GitHub API explicitly flags a `user_type` as "Bot", it is generally excluded.
- **Allowlist:** High-signal engineering tools like `gemini-code-assist` and `chatgpt-codex` are explicitly allowed even if they are flagged as bots, as they often provide actionable technical feedback.

| Category | Identifiers / Examples |
| :--- | :--- |
| **Exclusion Markers** | `codecov`, `sentry`, `linear-app`, `imgbot`, `greptile`, `coderabbit`, `devin-ai` |
| **Engineering Allowlist** | `gemini-code-assist`, `chatgpt-codex`, `codex` |

Sources: [scripts/lib/bots.py:10-44](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L10-L44), [scripts/lib/bots.py:100-112](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L100-L112)

## Content Boilerplate Stripping

The `strip_bot_boilerplate` function removes automated PR description footers and product chrome. This prevents trajectory data from being "polluted" by non-engineering context.

### Block-Level Removal
The engine uses complex regular expressions to identify and remove entire sections of text delimited by bot-specific markers.

- **Cursor & Devin Blocks:** Removes content between `<!-- CURSOR_SUMMARY -->` or `<!-- devin-review-badge-begin -->` tags.
- **CodeAnt Descriptions:** Detects and strips sections starting with `## **CodeAnt-AI Description**`.
- **Macroscope Notes:** Removes specific `[!NOTE]` blocks only if they contain the "Macroscope" attribution, preserving human-written notes.
- **Gemini Lifecycle Admonitions:** Specifically targets "sunset" or "cease" notices from Gemini Code Assist while ignoring general technical notes.

### Truncation Markers
If specific string markers are found, the engine truncates the text at the first occurrence of these "strong" boilerplate indicators:
- `💡 Usage Guide`
- `### Checking Your Pull Request`
- `Reviewed by [Cursor Bugbot]`

Sources: [scripts/lib/bots.py:46-137](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L46-L137), [tests/test_bots_and_secrets.py:46-110](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_bots_and_secrets.py#L46-L110)

## Validation Filtering

In addition to user and content filtering, the engine categorizes "Check Runs" to separate validation evidence (CI) from bot-driven reviews.

```mermaid
flowchart TD
    Check[Check Run Name] --> ReviewAppCheck{is_review_app_check?}
    ReviewAppCheck -->|True| TypeOther[Type: other / detail: review_apps]
    ReviewAppCheck -->|False| CICheck[Type: ci / detail: check runs]
```
This logic ensures that automated review comments from tools like `coderabbit` or `copilot-pull-request-reviewer` do not count as "CI pass" or "test pass" validation evidence.
Sources: [scripts/lib/normalize.py:27-56](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L27-L56), [scripts/lib/normalize.py:539-560](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py#L539-L560)

## Technical Implementation Details

### Regular Expressions for Block Detection
```python
## Example: Stripping Macroscope attribution within NOTE blocks
_NOTE_BLOCK = re.compile(
    r"(?im)(?:^|\n)[ \t]*>[ \t]*\[!NOTE\][ \t]*\n(?:[ \t]*>[^\n]*(?:\n|$))*",
)
_MACROSCOPE_ATTRIBUTION = re.compile(
    r"Macroscope\b.{0,80}?summari[sz]ed", re.DOTALL | re.IGNORECASE
)
```
Sources: [scripts/lib/bots.py:73-81](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L73-L81)

### Section Extraction
The `extract_section` function is used to isolate specific parts of a markdown document (like "Validation" or "Summary") while ignoring parenthetical summaries or noisy bot-generated headings. It uses a token-based matching strategy to reject parenthetical-only hits like `#### Commands run (summary)`.
Sources: [scripts/lib/bots.py:151-200](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py#L151-L200), [tests/test_bots_and_secrets.py:14-31](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_bots_and_secrets.py#L14-L31)

## Conclusion

The Bot Filtering Engine is critical for maintaining the "high-signal" requirement of Operation Prometheus datasets. By combining user identity checks with sophisticated markdown parsing, it effectively isolates the human-driven engineering trajectory from the surrounding automation noise present in modern GitHub repositories. This allows the project to generate clean training data for SFT and research agents without manual post-processing of bot-heavy review threads.

### Secret Redaction Engine

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [scripts/lib/secrets.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/secrets.py)
- [scripts/lib/bots.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/bots.py)
- [scripts/lib/normalize.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/scripts/lib/normalize.py)
- [tests/test_bots_and_secrets.py](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/tests/test_bots_and_secrets.py)
- [AGENTS.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/AGENTS.md)
- [docs/data-policy.md](https://github.com/rmems/operation-prometheus/blob/60ba1a34764b078bbed901717d74932426aa1923/docs/data-policy.md)

</details>

---

*Last updated: 2026-09-16*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/operation-prometheus) · local export `rmems-operation-prometheus-wiki-v1.md` · package tip `ecf551e` (main @ 0.1.0)*
