# Changelog

All notable changes to this project will be documented in this file. This project follows [Semantic Versioning](https://semver.org/).

## [0.12.1] - 2026-12-30

### Changed

- The agent skill describes WCAG 2.2 AA as the target, and the README no longer has a WCAG badge

## [0.12.0] - 2026-11-16

### Added

- `layered_assistant_conversation(conversation)` renders a conversation's messages and composer anywhere in a host app view, such as the main viewport, offering the models available to the conversation's owner. The same conversation can be open in the panel and the main viewport at once
- The install generator warns when Active Record encryption keys are missing, rather than leaving it to fail on the first provider save

### Changed

- The main composer's form id is now based on its conversation (`composer_form_conversation_1`) rather than the fixed `composer-form`

## [0.11.0] - 2026-11-16

### Added

- Provider API keys are checked as they are typed on the new and edit forms, by asking the provider to list its models, and badged Validated, Not validated or Couldn't verify. Saving checks again and refuses only a key the provider rejected, so an outage or a restricted key that can't list models never blocks saving. Key checks are rate limited to 20 a minute, as is saving a provider

### Changed

- Creating a provider now seeds its models by asking the provider which models its API key can use (Anthropic's models endpoint, or `<url>/models` for OpenAI-compatible providers), rather than reading the hand-maintained `data/models.json` catalogue, which is removed. Non-chat models are left out and only the newest 20 are added, or every model when the provider gives no dates (as Gemini does)

## [0.10.0] - 2026-11-15

### Breaking

- Conversations now use `conversation_<uuid>` public identifiers in their URLs instead of the previous random tokens. A migration replaces the uid of every existing conversation, so old conversation URLs stop resolving; the integer primary key is untouched. Run `bin/rails generate layered:assistant:migrations` and `bin/rails db:migrate` after upgrading

### Changed

- README and agent skill explain what streaming needs from the host app: a queue adapter that runs jobs in the background (not `:inline`), and a cable adapter the job process can reach (`solid_cable` or `redis` rather than `async` when jobs run in a separate worker)
- Agent skill no longer says the install generator writes a `scope` block; it documents ownership and an optional `owner` block

## [0.9.1] - 2026-10-04

### Changed

- A conversation's messages list is now a layered resource, so it gets the layered-resource-rails index - search, sortable columns and a row actions menu - like conversations do. Its breadcrumb now includes the conversation itself, and deleting a message uses the gem's flash wording ("Message deleted")

## [0.9.0] - 2026-10-04

### Added

- Together AI provider template (OpenAI-compatible, `https://api.together.ai/v1`), with a matching model catalogue entry, dummy app seed block, and `TOGETHER_API_KEY` in `.env.example`

### Changed

- Model catalogue refreshed with each provider's current models: Claude Opus 5.5, Sonnet 5.5 and Fable 5.1; GPT-6 Astra, GPT-6.1 Sol and GPT-6 Luna; Gemini 3.8 and 3.7 Flash; and newer Qwen, DeepSeek, GLM, Grok and Kimi releases on OpenRouter, Groq and Fireworks. Retired or restricted models are removed, including the Gemini 2.5 family and Groq's Compound systems, and OpenRouter's `qwen/qwen3.8-max`, which no longer resolves, is replaced by `qwen/qwen3.8-max-0902`
- Conversations are now a layered resource, so their list, new and edit screens use the layered-resource-rails views - search, sortable columns and a row actions menu - like assistants and providers do. The conversation itself is unchanged. Starting one from an assistant's conversations now goes to `assistants/:assistant_id/conversations/new` with that assistant chosen, and the flash messages use the gem's wording ("Conversation updated", "Conversation deleted")
- Cloud provider templates list the frontier labs first (Anthropic, OpenAI, Gemini, Mistral), followed by the inference providers in order of popularity (OpenRouter, Together AI, Groq, Fireworks)

## [0.8.0] - 2026-09-19

### Added

- Tools can say who may call them. A `permit` block on a tool narrows it to the conversations that satisfy it (`permit { |conversation| conversation.user&.admin? }`), and an `authorize_tool` block in the initialiser applies one rule across every tool, given the tool class and the conversation. An unpermitted tool is left out of the definitions sent to the provider and refused if the model asks for it anyway from an earlier turn's history. Both are inherited like the other declarations, and a block that raises denies the tool and logs rather than handing it over or failing the response. `authorize_tool` is left open when unconfigured, unlike `authorize`: tool calls already sit behind that block and behind the set of tools each assistant has been given, so nothing changes for an existing installation
- A tool that writes, spends or sends can put each call to the person talking before it runs, with `consent :always`. The call is recorded in the conversation with its arguments shown and nothing in it, the response stops there with the composer disabled, and it waits as long as it needs to, surviving a reload. Approving runs the tool and the response picks up where it left off; declining reports the refusal to the model as the tool's result, so it can say something useful about being turned down rather than the conversation dead-ending. Stopping the response declines whatever is outstanding. Calls in the same batch that need no consent still run while one waits. A tool that asks for consent needs both a user to ask and an owner to record the decision through, so it is never offered to a public assistant's conversation, where a waiting call could not be answered. Adds a `tool_status` column to `layered_assistant_messages`, null for every call that ran unattended

## [0.7.0] - 2026-09-10

### Added

- Fireworks provider template (OpenAI-compatible, `https://api.fireworks.ai/inference/v1`), with a matching model catalogue entry, dummy app seed block, and `FIREWORKS_API_KEY` in `.env.example`
- `Conversation#user`, a polymorphic association recording the signed-in person who started the conversation, held separately from `owner`. Ownership answers "which records may this request see" and can be redirected at an organisation with an owner block; the user answers "who is doing the talking" and is always whoever was signed in. The two are the same record until an owner block sends ownership elsewhere, and both are nil for an anonymous visitor on a public assistant. Tools read it as `user` alongside `owner`, so a tool can answer questions about the person who asked rather than only about the tenant they asked from. The conversations index now names the user in preference to the owner
- Tools are now given per assistant rather than shared by all of them. Registering a tool in the initialiser makes it available to pick; each assistant is then given its own set on its edit screen, held in a new `layered_assistant_assistant_tools` join table by tool name (tools are classes, not records, so a name whose class is no longer registered is ignored rather than raising). `ToolRegistry.for` intersects the assistant's set with the registry, and the runner re-checks it before executing, so a model that asks for a tool its assistant was not given gets an error back rather than a result. The owner check is unchanged and still applies on top: a public assistant's conversations only ever see tools declaring `self.public = true`
- Assistant messages record the model that actually served the response in a new `resolved_model` column, shown alongside the requested model in the message footer when the two differ. This makes routing models such as OpenRouter's Auto Router (`openrouter/auto-beta`) usable without losing track of what answered

### Fixed

- Model pickers are now scoped to the signed-in owner. `Model.available` is unscoped, so the assistant form's default-model select and the model picker on every conversation and panel composer listed enabled models belonging to *any* owner's providers, exposing their names across tenants. Models carry no owner of their own, so a new `scoped_models` helper filters them through their provider's owner, and an assistant's `default_model_id` is now resolved through it on write - an out-of-scope id 404s, as an out-of-scope `persona_id` already did
- The composer's `model_id` is now scoped too. Both the full-page and panel message controllers passed the posted id straight to the new message, so a request naming another owner's model had its response generated through that owner's provider, on their API key. The id now resolves through `scoped_models` and an out-of-scope one 404s. The public composers were never affected - they take the model from the assistant, not from the request

### Changed

- A tool subclassed to share logic inherits its parent's `description`, `public` flag and arguments, adding its own and overriding any it redeclares by name. Declarations live in class instance variables, which Ruby does not inherit, so previously a subclass silently lost all three - and stayed callable, offered to the model with no description and an empty schema. `tool_name` stays per class, since two tools answering to one name would collide in the registry
- **Breaking**: a tool declares whether a public assistant may offer it with `self.public = true`, replacing `requires_owner false`. The word now matches `public` on Assistant, and the default is unchanged - tools are private, and withheld from the ownerless conversations a public assistant has. It is an attribute rather than a `public true` DSL because `public` is Ruby's own method-visibility keyword: a class method of that name would shadow it, and a tool whose body used a bare `public` to reopen visibility would silently mark itself callable by anonymous visitors
- **Breaking**: an assistant with no tools selected now calls no tools. Previously every registered tool was offered to every assistant, so after upgrading you need to give each assistant its tools on its edit screen (or with `assistant.update!(tool_names: [ ... ])`) before it will call anything
- The personas, skills, providers, models and assistants CRUD screens are now generated by [`layered-resource-rails`](https://github.com/layered-ai-public/layered-resource-rails), a new runtime dependency at `~> 0.2`, in place of their hand-written controllers and views. Each screen gains search, sortable column headers and a row actions menu. Routes, URL helpers and ownership behaviour are unchanged - every resource scopes reads and stamps the owner through the engine's existing `scoped`/`current_owner!` helpers, so out-of-scope ids still 404
- Two provider behaviours do not fit the managed form and stay local: creating a provider still seeds its models from the catalogue, through a controller that overrides `create` alone, and the new-provider template picker keeps an ejected `new` template (held at `layered/assistant/providers` rather than the gem's `layered/providers` prefix, since engine view paths are global and the shorter path would also answer a host app's own `layered_resources :providers`). The choice of whether to seed a provider's models is now a select rather than a radio pair
- Flash messages on the migrated screens now read "Skill created" rather than "Skill was successfully created", and a record's delete action has moved from the bottom of its edit form into the index row's actions menu
- The nested models screen names its provider in the breadcrumb trail (Providers / Anthropic) instead of linking to Providers alone
- An assistant's name on the index now links to its edit page rather than to its conversations, matching every other index; its conversation count still links to the conversations. Its skills are picked with a combobox rather than a list of checkboxes, and `public` is a checkbox rather than a switch
- Bump `layered-ui-rails` from `~> 0.22` to `~> 0.25`, picking up the combobox control (`l_ui_combobox` and `as: :combobox` form fields), the Devise account settings screen with the sidebar account menu, view ejection, and the `--l-ui-navigation-width` token. No engine views needed changes; the dummy app now permits `name` for `:account_update` so the new Settings screen can save it
- Updated `data/models.json` with the latest models for each provider, ordered by recency and popularity

### Breaking

- Removed `Layered::Assistant.scope` configuration block. Engine records are now scoped to the signed-in user via a polymorphic `owner` association on every owner-bearing model (`Assistant`, `Conversation`, `Provider`, `Persona`, `Skill`), with reads filtered through `Model.owned_by(current_owner)` in controllers; when there is no signed-in user, `owned_by(nil)` returns no records rather than exposing unowned ones, and create actions raise `Layered::Assistant::MissingOwnerError` rather than persisting an invisible unowned record. The owner defaults to `l_ui_current_user` and hosts that want a different ownership boundary (e.g. an organisation) - including those that previously customised the scope block - should configure a `Layered::Assistant.owner` block in the initialiser instead

## [0.6.0] - 2026-07-14

### Added

- RuboCop linting via `rubocop-rails-omakase`, with a `lint` job in CI

### Changed

- Bump `layered-ui-rails` from `~> 0.10` to `~> 0.22` and migrate engine views, JS, and the dummy app for the breaking changes across that range: new BEM class names (utility/container/radio renames, strict BEM with every modifier paired with its base class, `l-ui-table__action` on table action links, `l-ui-checkbox` on checkbox inputs), renamed classes (`l-ui-select-wrapper` → `l-ui-select-container`, `l-ui-label--checkbox` → `l-ui-checkbox-container__label`, removed `l-ui--mr-2`), and opt-in section heading dividers (`l-ui-heading--section` on the setup page). The dummy app now imports the UI stylesheet from the engine's `builds/tailwind` path and regenerates `layered_ui_overrides.css` from v0.22.0, replacing the generator-copied local stylesheet; CI builds Tailwind before running tests
- Streaming render is now block-atomic: only fully-closed top-level markdown blocks are rendered, with a typing indicator standing in for the in-progress block. Each closed block fades in once when it arrives, replacing the previous per-token reconciliation

## [0.5.0] - 2026-05-03

### Breaking

- Minimum Ruby version raised to 3.3.0 (follows the `layered-ui-rails` 0.10 bump; Ruby 3.2 is EOL). CI matrix now covers Ruby 3.3, 3.4, and 4.0.

### Added

- `layered:assistant:install_agent_skill` generator that copies a `layered-assistant-rails` Claude Code skill into host apps' `.claude/skills/`, covering installation, authorization, scoping, and panel mounting
- Six SVG navigation icons under `app/assets/images/layered_assistant/` (assistants, conversations, personas, providers, skills, spanner) and an asset path entry on the engine so host apps can resolve them

### Changed

- Bump `layered-ui-rails` to `~> 0.10`
- Adopt the new `l_ui_navigation_section` nested navigation helper in the host navigation partial, with icons applied to every nav item

## [0.4.1] - 2026-04-26

### Changed

- Bump `layered-ui-rails` to `~> 0.9`
- Adopt `l_ui_title_bar` helper across engine views (assistants, conversations, messages, models, personas, providers, skills, public assistants, setup) for consistent page headings

### Removed

- Empty CSS distribution from the install generator. The gem no longer ships an `app/assets/tailwind/layered/assistant/styles.css` file or injects a `@import "layered_assistant"` line into host `application.css` - all engine styles come from `layered-ui-rails`

## [0.4.0] - 2026-04-25

### Breaking

- Bump `layered-ui-rails` to `~> 0.8`. Host apps with a customised `layered_ui_overrides.css` must migrate values from HSL channels (e.g. `220 80% 55%`) to full CSS colors, preferably `oklch()`. See the layered-ui-rails 0.8 changelog for details.

### Added

- Anthropic: Claude Opus 4.7 (`claude-opus-4-7`) added to the model catalogue
- OpenAI: GPT-5.5 and GPT-5.5 Pro added; GPT-5.4 lineup expanded with Mini and Nano variants
- Gemini: Gemini 3 Flash Preview and Gemini 3.1 Flash-Lite Preview added
- `Models::CreateService` reads from the gem's local `data/models.json` in development, making catalogue edits visible without a publish step

### Changed

- Scroll-to-bottom button no longer renders an inner `<img>`; the chevron icon is now baked into `l-ui-scroll-to-bottom` via CSS in layered-ui-rails 0.8
- OpenRouter catalogue refreshed to current top-traffic third-party models; Grok 3 and the Llama 4 entries dropped
- Groq catalogue trimmed to current production models; preview-only entries (Llama 4 Maverick/Scout, Qwen 3 32B, Kimi K2) removed
- Mistral entries renamed to friendlier names (Mistral Large 3, Medium 3.1, Small 4)

## [0.3.2] - 2026-04-09

### Added

- Skill model with full CRUD, assistant binding, and system prompt composition - skills provide reusable passive instruction blocks that can be assigned to assistants and are included in the system prompt

### Changed

- Bump `layered-ui-rails` to 0.2.5

## [0.3.1] - 2026-04-09

### Added

- Persona model with full CRUD, assistant binding, and system prompt composition - personas provide reusable personality/behaviour instructions that can be assigned to assistants

### Changed

- Bump `layered-ui-rails` to 0.2.4

## [0.3.0] - 2026-04-06

### Breaking

- Rename `assistant.system_prompt` column to `assistant.instructions` - existing data is not migrated as the gem is pre-release

### Changed

- Snapshot assistant instructions as a system message when a conversation is created, decoupling conversations from later prompt edits
- Bump dependency on `layered-ui-rails` to `~> 0.2.3`

## [0.2.2] - 2026-04-06

### Added

- Generator tests for install and migrations generators covering CSS/JS injection, idempotency, quote tolerance, initialiser creation, route mounting, migration copying, and sequential timestamps
- Regression tests for owner assignment on assistant and provider create
- Regression tests for out-of-scope `assistant_id` rejection on conversation create (both full-page and panel paths)

### Changed

- Narrow Rails compatibility claim to >= 8.0 across README, gemspec, and CLAUDE.md; pin engine migrations to `Migration[8.0]` for consistency
- Install generator uses regex matching for import detection and injection, tolerating single/double quotes, optional `./` prefix, and optional semicolons
- Migrations generator uses `destination_root` instead of absolute `Rails.root` paths, enabling proper test framework support
- Include `NOTICE` in packaged gem files for Apache-2.0 compliance

### Fixed

- CI badge image URL in README now points to layered-assistant-rails (was layered-ui-rails)
- Setup page now documents the `api_request_timeout` configuration option
- Post-install message correctly states JS import is placed after `layered_ui` (was `@hotwired/turbo-rails`)
- Panel header helper now forwards blocks, fixing the "Assistant" fallback text for public users and eliminating the "block may be ignored" runtime warning

## [0.2.1] - 2026-04-03

### Added

- Page title and conversation select update dynamically when a conversation is named after the first message

### Maintenance

- Update dummy app gems

### Changed

- Rewrite Claude Code review action prompt with severity-based output format and stricter diff scoping
- Streaming preview now renders markdown server-side with Kramdown, eliminating parser drift between preview and final output
- Removed client-side `marked` dependency - the server is the single markdown authority
- Throttle streaming broadcasts to once per 25ms to limit server-side Kramdown re-parses

### Fixed

- Composer now shows the stop button instead of a disabled send button when the page is refreshed during an in-flight response
- Public conversation page now sets the HTML page title
- Kramdown no longer drops tables that immediately follow headings (missing blank line)

## [0.2.0] - 2026-04-01

### Changed

- Bump dependency on `layered-ui-rails` to `~> 0.2.1`
- `layered-ui-rails 0.2.1` adds `tailwindcss-rails (~> 4.0)` as a transitive dependency

## [0.1.3] - 2026-03-26

### Added

- Conversation select dropdown on the full-screen public conversation page, allowing guest users to switch between or start new conversations
- Signed-out navigation includes a link to the public assistants listing

### Changed

- Pin navigation as a persistent sidebar on desktop in the backend layout, using the new `l-ui-body--always-show-navigation` modifier from `layered-ui-rails`
- Public assistant show page immediately starts a new conversation and opens it full-screen
- Public conversation show page renders full-screen (no header, no panel, no pinned navigation)

## [0.1.2] - 2026-03-24

### Added

- Response timing metrics (tok/s, TTFT) on assistant messages with tooltip display
- Model, tokens, tok/s, and TTFT columns on the admin messages table
- `api_request_timeout` configuration option - total timeout in seconds for API requests including the full streaming response (default: 210)
- Response timeout UI - replaces the typing indicator with an error notice if a response does not complete within the timeout

### Changed

- Refactor `ChunkService` into `ChunkParser` (single protocol-aware parser) and `ResponseTimer` for cleaner separation of concerns
- Move engine settings from ENV vars to the engine initializer
- Provider protocols use lowercase names with I18n labels
- Scope models to avoid name collisions
- Increase Anthropic max_tokens (mandatory param) limit to 8192 to support newer models
- Reduce client-side responding timeout from 60s to 30s
- Messages re-sorted by `created_at` on delivery to enforce correct display order

### Fixed

- Tok/s and TTFT now display for stopped responses
- Serialise `stop_response!` at conversation level to close race condition on concurrent stop requests
- Do not lose chunk if save fails during streaming
- Handle token estimations for stopped messages
- Fixed race condition where user message could display after assistant message due to out-of-order ActionCable broadcasts
- Fix unnecessary DB query in public message endpoints
- SessionConversations now use uid for lookups
- Remove additional top margin from forms

## [0.1.1] - 2026-03-15

### Added

- Stop button to cancel an in-progress assistant response

### Changed

- Send button is disabled when the composer input is empty

## [0.1.0] - 2026-03-14

Initial release.

### Added

- Multi-provider AI assistant engine for Rails 8+ with support for Anthropic, OpenAI, Mistral, and OpenAI-compatible local APIs (Ollama, LM Studio, etc.)
- Streaming responses via Turbo Streams with token fade-in animation and chunked markdown rendering
- Full conversation UI with composer, message history, and automatic conversation naming
- Configurable assistants with system prompts and default model selection
- Provider and model management with encrypted API secrets and provider templates
- Model sync service for fetching available models from providers
- Panel mode for embedding the assistant in the `layered-ui-rails` side panel via Turbo Frames
- Token usage tracking with estimates when provider totals are unavailable
- Guest conversation management
- Configurable authentication block with a `l_assistant_accessible?` view helper
- Install generator (`layered:assistant:install`) to copy CSS, register JS imports, and verify `layered-ui-rails` is present
- Migrations generator (`layered:assistant:migrations`) to copy engine migrations into the host app
- Polymorphic owner and subject associations for tying conversations to application records
- Kamal deployment support
- Accessibility work towards WCAG 2.2 AA
