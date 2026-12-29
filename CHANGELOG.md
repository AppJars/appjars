# Changelog

Every AppJar release, newest first. Each entry matches a
[GitHub release](https://github.com/AppJars/appjars/releases) and the artifacts published for that
version to `https://maven.appjars.com`.

Each AppJar has its own version number and its own release cadence; this file is the one place where
all of them are recorded together. Versions follow [semantic versioning](https://semver.org/): a
major version means the public API changed and an upgrade may require work on your side.

Every AppJar can be used free of charge. Free mode restricts how much you can run through it, and
holds some capabilities back for a licensed installation. Installing a license lifts the restrictions
with no code changes. What free mode allows for each AppJar is listed in the
[licensing documentation](https://docs.appjars.com/licensing/#free-mode-limits).

## AI Support 2.4.0 — 2026-12-29

A minor release, adding MCP servers, an embedded chat that knows the users of your site, a home
page, greetings and actions for its bubble, and display names, with many refinements to the chat.

### MCP servers

- **Assistants can call the tools of remote MCP servers.** Add each server, with its Streamable HTTP
  endpoint, in the new **MCP servers** view (`as/mcp-servers`), and choose which ones an assistant
  calls in its **Tools & MCP servers** tab.
- **Headers** can be set per server, for example for the API key of a third-party service, and
  **Test** connects to the server and lists its tools, or says why it could not.
- **Identify the user**, off by default, sends the server a short-lived signed token that names the
  user the assistant is answering, so its tools can act on that user's behalf. It needs an EC P-256
  key in `appjars.aisupport.mcp.signing-key`; the public key is served at `/api/mcp/jwks.json`.
- The answer shows when the assistant is **using a tool** or consulting an external service.

### Embedded chat: who it serves

- **Identified users.** A site can open the chat as its own signed-in user, through an assertion
  signed by the site's server. Their conversations follow them across browsers.
- **Settings per audience.** Each web channel sets, separately for **Identified users** and
  **Anonymous visitors**, whether they may chat, their message limits, the features they get and how
  long their chats are kept. Empty limits take the value of the application properties.
- **A conversation per record.** The `topic` attribute ties the chat to what the page shows, such as
  an order or a ticket, and reopens its latest conversation when the user comes back.
- **Mentions of people of the site.** Implement `SiteDirectory` to decide whom an identified user
  may mention and bring into the chat.
- The form of a web channel shows the **code to paste** into the site.

### Embedded chat: how it looks and starts

- **Home page.** The bubble can open on a home page with a greeting, the actions you choose and the
  user's latest conversations. Declare a `HomePageBrand` bean to show your brand on it.
- **Actions.** The bubble can offer up to five actions: open the chat, talk to a support person,
  open a page, or tell the site through an `action` event.
- **Greetings.** Users who have never written can be greeted once, with a short message next to the
  bubble or with a welcome that opens the chat, from the assistant or from a person of your team.
- **Inline and docked chat.** `presentation="inline"` lays the chat out inside the page and
  `presentation="dock"` shows it in a side panel. The page controls both through `opened`, and the
  user can resize them.
- **Reply previews** show next to the closed bubble. A keyboard shortcut and the unread count in the
  page's title are optional.

### Chat experience

- **Display names** replace usernames in messages, mentions, avatars, notifications and filters.
  They come from your `AuthenticatedUserProvider`, from the site, or from the messaging channel, and
  `UserProfileService` sets or corrects them.
- **WhatsApp profile names** keep their spaces
  ([#24](https://github.com/AppJars/appjars/issues/24)).
- **The assistant can mention** the people taking part in the conversation, who are notified.
- **Participants can leave** a chat from the bubble, and a web channel can let them turn its
  assistant off and on.
- The bubble opens larger, remembers its size and can go **full screen**. Messages that others send
  in a row are grouped, and today's messages show only their time.
- **Shift+Enter** adds a line break, and messages keep their line breaks. The up arrow in the empty
  box brings back the last message sent.
- A closed conversation shows a panel to **rate it** or start a new one.
- **Accessibility**: named icon buttons, larger touch targets, better contrast in light and dark
  themes, and support for reduced motion.

### Tools

- `DocumentImages.read` returns the images inside Word, Excel, PowerPoint, RTF and OpenDocument
  files, so a tool can hand them to the model along with the text.

### Fixes

- **Upload limits**, both size and number of files, are enforced by AI Support itself, whatever
  Vaadin version the application runs. A voice note counts as one of the files of its message.
- **Attachments**: replacing a file with another of the same name keeps the new one, in the chat and
  in the **Documents** view.
- **Stopping an answer** also takes effect between the tools it calls.
- An answer keeps the text the model writes **before calling a tool**, and messaging channels
  deliver each answer once.
- Messages sent while the assistant is answering are **answered in order**.
- **Voice notes** recorded in any supported browser can be played from any point.
- **Mentions** work in the chat embedded in another site.
- **Avatars** show at most two initials.
- The default **date and time patterns** are now `dd/MM/yy` and `hh:mm a`.

### Upgrading

**Database.** `ddl-auto=update` adds the new tables and columns. A database whose schema is managed
otherwise needs them before 2.4.0 starts. On PostgreSQL, back up the database and run this script
once:

```sql
BEGIN;

-- Display names
CREATE TABLE as_user_profile (
  id bigint GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  username varchar(255) NOT NULL UNIQUE,
  display_name varchar(255)
);

-- MCP servers
CREATE TABLE as_mcp_server (
  id bigint GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  name varchar(255) NOT NULL,
  url varchar(2048) NOT NULL,
  enabled boolean NOT NULL,
  identify_user boolean
);
CREATE TABLE as_mcp_server_header (
  server_id bigint NOT NULL REFERENCES as_mcp_server (id),
  name varchar(255) NOT NULL,
  value text,
  PRIMARY KEY (server_id, name)
);
CREATE TABLE as_assistant_mcp_servers (
  assistant_id bigint NOT NULL REFERENCES as_assistant (id),
  mcp_server_id bigint NOT NULL REFERENCES as_mcp_server (id)
);

-- Topics and greetings
ALTER TABLE as_session ADD COLUMN topic varchar(128);
CREATE INDEX as_session_channel_user_topic_idx
  ON as_session (channel_id, user_id, topic, last_public_activity);
ALTER TABLE as_message
  ADD COLUMN welcome_text text,
  ADD COLUMN welcome_sender varchar(255),
  ADD COLUMN welcome_sender_name varchar(255);
CREATE TABLE as_web_greeting (
  id bigint GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  channel_id bigint NOT NULL,
  username varchar(255) NOT NULL,
  greeted_at timestamp(6) with time zone NOT NULL,
  CONSTRAINT as_web_greeting_channel_user_uk UNIQUE (channel_id, username)
);

-- Web channels: sign-in, actions of the bubble, and the same settings for each audience
ALTER TABLE as_channel_web
  ADD COLUMN identity_issuer varchar(255),
  ADD COLUMN identity_public_key varchar(1024),
  ADD COLUMN identity_namespace varchar(16) UNIQUE;
CREATE TABLE as_channel_web_action (
  channel_id bigint NOT NULL REFERENCES as_channel_web (id),
  position integer NOT NULL CHECK (position >= 0),
  identified boolean NOT NULL,
  action_id varchar(64) NOT NULL,
  title_key varchar(255) NOT NULL,
  subtitle_key varchar(255),
  target varchar(255) NOT NULL,
  url varchar(2048),
  icon varchar(64),
  PRIMARY KEY (channel_id, position)
);
DO $$
DECLARE
  audience text;
  setting text;
BEGIN
  FOREACH audience IN ARRAY ARRAY['anonymous', 'identified'] LOOP
    FOREACH setting IN ARRAY ARRAY[
      'allowed boolean', 'attachments boolean', 'mentions boolean', 'session_filter boolean',
      'chat_links boolean', 'assistant_switch boolean', 'reply_previews boolean',
      'open_shortcut boolean', 'open_shortcut_keys varchar(64)', 'unread_in_title boolean',
      'messages_per_minute integer', 'messages_per_hour integer',
      'messages_per_address_per_hour integer', 'messages_per_day integer',
      'purge_after_days integer', 'greeting varchar(255)', 'greeting_key varchar(255)',
      'greeting_teaser_key varchar(255)', 'greeting_delay_seconds integer',
      'greeting_duration_seconds integer', 'greeting_sender varchar(255)',
      'greeting_sender_name varchar(255)', 'greeting_replier varchar(255)',
      'launcher varchar(255)', 'home_title_key varchar(255)', 'home_subtitle_key varchar(255)',
      'support_person varchar(255)', 'support_person_name varchar(255)'] LOOP
      EXECUTE format('ALTER TABLE as_channel_web ADD COLUMN %s_%s', audience, setting);
    END LOOP;
  END LOOP;
END $$;

COMMIT;
```

Existing web channels keep serving anonymous visitors only, and existing assistants call no MCP
server.

**Access to the MCP servers view.** Like the other administration views, it opens for any signed-in
user. Restrict it to administrators in your application's security configuration: whoever edits a
server decides where its headers and the users' tokens are sent.

**Reserved usernames.** Do not give your application's users names that start with `ext:`, or with a
channel type and a colon, such as `whatsapp:`. New sessions of the messaging channels belong to the
user's id on the platform (`whatsapp:<id>`) instead of the profile name. Existing sessions keep
their owner.

**Embedded chat.** Review these changes in behaviour:

- The `limits.visitor-*` and `limits.address-per-hour` properties are now defaults that each web
  channel can override. `limits.per-day` still caps all the embedded chats together.
- The scheduled purge deletes the chats of anonymous visitors. Those of identified users are kept
  unless their channel says otherwise.
- Vaadin's loading bar no longer shows on the embedding page. Set
  `appjars.aisupport.integrations.embedded-chat.loading-indicator=true` to bring it back.
- Reply previews are on. Set
  `appjars.aisupport.integrations.embedded-chat.features.reply-previews=false`, or turn them off in
  the channel, to hide them.

**Multipart uploads.** The servlet container reads a multipart request before the chat does, so set
`spring.servlet.multipart.max-file-size` and `spring.servlet.multipart.max-request-size` in your
application, or the multipart limits of the Vaadin servlet if it is not mapped to `/*`.

**Custom assistant rules.** If you set `appjars.aisupport.assistant.rules-file`, add to your file
how mentions work: "In the content, a mention is a code span with @ and the name of who it mentions.
A request may start with a Participants section: mentioning one of them, exactly as listed, notifies
them, and a mention of anybody else notifies nobody. Do not mention anybody on your own initiative."

### API changes

- `ChannelService` gains `countSessionsOfIdentityNamespace(String)` and
  `deleteSessionsOfIdentityNamespace(String)`. Applications that implement the interface themselves
  must implement them.
- New services: `McpServerService` and `UserProfileService`. New extension points: `SiteDirectory`
  and `HomePageBrand`.
- `HelpRequestedEvent` is published as a Spring application event when a user asks a person for
  help, so your application can tell them by email or any other means.
- `UserDto` gains `displayName`, `AssistantDto` gains `mcpServers` and `SessionDto` gains `topic`.
- The previous all-arguments constructors of `UserDto`, `AssistantDto`, `SessionDto`, `MessageDto`,
  `WebChannelDto`, `AssistantFilter` and `SessionFilter`, and the previous constructor of
  `AssistantView`, are deprecated for removal. Use the builders of the DTOs and filters.

### License

This version is distributed under [version 2 of the AppJars Software License
Agreement](https://www.appjars.com/legal/license/v2/), in which Flowing Code S.A. is the licensor.
Earlier versions keep the agreement they were released with.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.1.1.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/ai-support-2.4.0) ·
[Getting started](https://docs.appjars.com/ai-support/getting-started/) ·
[Documentation](https://docs.appjars.com/ai-support/overview/) ·
[Pricing](https://www.appjars.com/catalog/ai-support/)

## Activity Log 2.1.2 — 2026-12-16

A patch release that improves the readability of the calendar in the extractor and remover editors.

### Fixes

- The **selected date** is now painted with the Lumo primary color, so its text is easy to read in
  the light and dark themes.
- **Dates covered by a timestamp filter** now use the Lumo primary text color, which gives them more
  contrast in both themes.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.0.3.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/activity-log-2.1.2) ·
[Getting started](https://docs.appjars.com/activity-log/getting-started/) ·
[Documentation](https://docs.appjars.com/activity-log/overview/) ·
[Pricing](https://www.appjars.com/catalog/activity-log/)

## User Profile 2.0.3 — 2026-11-19

A patch release that tidies how the UI module is auto-configured.

### Fixes

- The **UI module** now registers its auto-configuration only through `AutoConfiguration.imports`,
  the mechanism Spring Boot 4 reads. The outdated `META-INF/spring.factories` entry is gone, so
  tools that still scan that file find nothing to load from it.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.0.3.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/user-profile-2.0.3) ·
[Getting started](https://docs.appjars.com/user-profile/getting-started/) ·
[Documentation](https://docs.appjars.com/user-profile/overview/) ·
[Pricing](https://www.appjars.com/catalog/user-profile/)

## User Manager 2.0.3 — 2026-11-19

A patch release with a fix to the **Views** view.

### Fixes

- The **View name** filter now ignores case, as the **View URL** filter already did, so typing
  `users` finds a view named `UsersView`.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.0.3.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/user-manager-2.0.3) ·
[Getting started](https://docs.appjars.com/user-manager/getting-started/) ·
[Documentation](https://docs.appjars.com/user-manager/overview/) ·
[Pricing](https://www.appjars.com/catalog/user-manager/)

## Issue Tracker 2.1.0 — 2026-11-19

A minor release, with faster lists, fetch plans in the service API, a warning when email is not
configured, and better coexistence with the host application's logging and caching.

### Lists and performance

- The **issue, time entry and project lists** load significantly faster, with fewer and lighter
  database queries.
- **Totals** are computed only for the columns the user selects, and the selection is kept when the
  filters change. Totals always reflect the current custom field configuration.

### Projects and filters

- Changing a **project's parent** moves its whole subtree and keeps the hierarchy consistent. Moving
  a project under itself or one of its subprojects is rejected, and the parent picker no longer
  offers the project's own subprojects.
- **History filters** (status, tracker, priority and version, including "has never been") return
  accurate results.
- Deleting an issue that no longer exists reports it by number.

### Email

- The application **starts without a mail sender**. When `spring.mail.host` is not set,
  notifications are disabled, the startup log says so, and the **Email notifications** settings tab
  shows a warning.

### Upgrading

**Schemas created by Hibernate** from 2.0.3 or earlier have unique constraints that, for example,
keep a project from having a second version. `ddl-auto=update` does not drop them. Dropping them is
optional: without it the application starts and behaves as in 2.0.3. On PostgreSQL, list them:

```sql
SELECT conrelid::regclass AS table_name, conname, pg_get_constraintdef(oid)
FROM pg_constraint
WHERE contype = 'u'
  AND conrelid::regclass::text IN ('versions', 'queries', 'projects');
```

Then drop the ones on `versions.project_id`, `queries.project_id`, `projects.default_version_id`,
`projects.default_assigned_to_id` and `projects.default_issue_query_id`, for example:

```sql
ALTER TABLE versions DROP CONSTRAINT <conname>;
```

- **Logging is left to your application.** Issue Tracker no longer brings in the Log4j 2 starter, so
  it runs with Spring Boot's default Logback setup. If your application logs with Log4j 2, declare
  `spring-boot-starter-log4j2` and exclude `spring-boot-starter-logging` in your own build.
- **The Issue Tracker cache manager is no longer the application's default `CacheManager`**, so it
  coexists with the host application's own and with other AppJars. Code that evicts Issue Tracker
  caches must inject it by name, with `@Qualifier(IssueTrackerCacheConfiguration.CACHE_MANAGER)`;
  injected by type, it gets the application's default cache manager. When the application defines
  none, Issue Tracker registers an in-memory fallback.
- Users nested in issue and time entry lists, and those returned by `UserService.findVisibleUsers`,
  carry only the fields needed to display them.
- Within an HTTP request, the logged-in user, the permission contexts and the built-in roles are
  resolved once. The permission contexts are shared by every caller in the request: treat them as
  read-only.

### API changes

- **Fetch plans.** Service and DAO methods that take a `FetchPlan` return DTOs that carry only the
  associations of the plan, and reading any other association throws
  `AssociationNotLoadedException`. Methods without a plan keep the 2.0 behaviour; the JVM system
  property `appjars.issuetracker.fetch-plan.strict=true` makes them fail fast as well.
  `CustomFieldDto.getProjects()` and `EnabledModuleDto.getProject()` are now references: load the
  project through `ProjectService`.
- `IssueService`, `ProjectService`, `TimeEntryService`, `PermissionService`, `NotificationService`
  and `ProjectDao` gain methods. Applications that implement any of these interfaces themselves must
  implement them. `ProjectDao` also gains the default method `moveSubtree`.
- `SettingsView` and `EmailNotificationSettingsView` gain constructors that take a
  `NotificationService`. The previous constructors are deprecated and show no email warning.
- Deprecated, with replacements: `ProjectExtras` and `ProjectDao.findById(Integer, ProjectExtras)`
  (use `findById(Integer, FetchPlan)`), `ProjectService.findRecursiveChildren(Integer)` (use the
  overload with a `FetchPlan`), the all-arguments constructors of `ProjectDto`, `QueryDto`,
  `UserDto`, `VersionDto` and `CustomFieldDto` (use the builders), and
  `IssueTrackerAutoConfiguration.issueTrackerCacheManager()` (use the `issueTrackerCacheManager`
  bean).

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.0.3.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/issue-tracker-2.1.0) ·
[Getting started](https://docs.appjars.com/issue-tracker/getting-started/) ·
[Documentation](https://docs.appjars.com/issue-tracker/overview/) ·
[Pricing](https://www.appjars.com/catalog/issue-tracker/)

## Dynamic Menu 2.1.1 — 2026-11-19

A patch release that aligns Dynamic Menu with the other AppJars on appjars-utils 2.0.3.

### Fixes

- **appjars-utils 2.0.3** is now the minimum version, the one the other AppJars already require, so
  an application that combines them resolves a single version.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.0.3.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/dynamic-menu-2.1.1) ·
[Getting started](https://docs.appjars.com/dynamic-menu/getting-started/) ·
[Documentation](https://docs.appjars.com/dynamic-menu/overview/) ·
[Pricing](https://www.appjars.com/catalog/dynamic-menu/)

## Data Query 1.0.2 — 2026-11-19

A patch release that aligns Data Query's dependencies with the other AppJars.

### Upgrading

- **Logging is left to your application.** Data Query logs through SLF4J only and no longer brings
  in the Log4j 2 starter, so it runs with Spring Boot's default Logback setup and needs no
  exclusions. If your application logs with Log4j 2, declare `spring-boot-starter-log4j2` in your
  own build.

### Fixes

- **appjars-utils 2.0.3** is now the minimum version, the one the other AppJars already require, so
  an application that combines them resolves a single version.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.0.3.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/data-query-1.0.2) ·
[Getting started](https://docs.appjars.com/data-query/getting-started/) ·
[Documentation](https://docs.appjars.com/data-query/overview/) ·
[Pricing](https://www.appjars.com/catalog/data-query/)

## AI Support 2.3.0 — 2026-11-19

A minor release, adding the OpenAI Responses API, reasoning effort and image detail per LLM, and
images returned by tools, with fixes to the embedded chat, drafts and the messaging channels.

### OpenAI models

- **Each OpenAI LLM chooses its API**: Chat Completions, the default and what existing LLMs keep, or
  Responses, which tools need with OpenAI's reasoning models. On Responses, attachments are limited
  to text, images and PDFs, and nothing is stored at OpenAI.
- **Reasoning effort** can be set per OpenAI LLM and is sent to the model as typed. Left empty, the
  model's default applies.
- **Image detail** can be set per OpenAI LLM: `low` (the default), `high` or `auto`. A higher level
  lets the model read small text in screenshots, at more tokens per image
  ([#25](https://github.com/AppJars/appjars/issues/25)).

### Tools

- **Tools can return images** (`Image`, `ImageContent` or a list of contents). Each image is stored
  once as an internal attachment, the chat memory holds a reference to it, and only the model
  receives it. A model that cannot read images in tool results (OpenAI on Chat Completions, and
  Ollama) gets a note naming each image instead.
- Images returned by tools are deleted when their session is closed, or with their turn when the
  model rejects it.
- **LangChain4j 1.23.0** is now used. Compile your `@Tool` beans against `langchain4j-core` 1.23.0
  if your build does not already get it through `appjars-ai-support-business-impl`.

### Dates

- **Message dates are sent to the model as UTC** (ISO 8601). State the time zone of your business or
  your users in the assistant prompt, for example: "Message dates are in UTC. Our customers are in
  Argentina (America/Argentina/Buenos_Aires): convert those dates to that time zone to know the
  customer's current date and time, and give every date and time in it."

### Fixes

- The **embedded chat** supports file uploads and voice notes, recording and playback, when it is
  hosted on a different origin than the page.
- The voice buttons of the embedded chat keep the Lumo theme, and a voice note can be played again
  as soon as it ends.
- A message is **sent once**, however often Send or Enter is pressed.
- The **session filter** includes the whole end day.
- **Deleting or closing a conversation** with unsent text discards its draft, and the chat moves on
  to a new conversation ([#22](https://github.com/AppJars/appjars/issues/22)).
- A disabled system LLM transcribes nothing, and the application says so at startup.
- The **LLM Inspector** handles answers with many context items, and keeps the questions of an
  answer in the same order on every page.
- **WhatsApp** messages from contacts without a profile name, or whose phone number is hidden, are
  read and answered ([#21](https://github.com/AppJars/appjars/issues/21)).
- **Messenger and Instagram** payloads of every shape are read, and content the chat cannot display
  leaves a notice in the session for administrators.

### Upgrading

**Attachment content is now stored as text.** On PostgreSQL, earlier versions stored it in large
objects. Run the script below once, with the application stopped and before starting 2.3.0, also
when you use `ddl-auto=update`: Hibernate's schema update changes the column type without reading
the large objects, which leaves every attachment without its content. Back up the database first:
once freed, the large objects can only be recovered from a backup.

Save the script as `migration.sql` and run it with `psql`, as the application's database user, with
autocommit and not inside a transaction, since its second step commits as it goes:

```sh
psql -X -U <user> -d <database> -v ON_ERROR_STOP=1 -f migration.sql
```

Stopped at any point, it resumes when run again, and once done, running it again changes nothing. Do
not drop a leftover `as_message_attachment_lo_cleanup` table by hand: it lists the large objects
still to free.

```sql
-- 1. Convert the column and list its large objects, in one transaction
BEGIN;
LOCK TABLE as_message_attachment IN ACCESS EXCLUSIVE MODE;
DO $$
BEGIN
  IF (SELECT atttypid FROM pg_attribute
      WHERE attrelid = 'as_message_attachment'::regclass AND attname = 'text_content')
      IS DISTINCT FROM 'oid'::regtype THEN
    RETURN;
  END IF;
  CREATE TABLE as_message_attachment_lo_cleanup AS
    SELECT DISTINCT text_content AS lo FROM as_message_attachment WHERE text_content IS NOT NULL;
  ALTER TABLE as_message_attachment
    ALTER COLUMN text_content TYPE text USING convert_from(lo_get(text_content), 'UTF8');
END $$;
COMMIT;

-- 2. Free them 1000 per transaction: each lo_unlink holds a lock until its transaction ends
DO $$
DECLARE
  freed int;
BEGIN
  IF to_regclass('as_message_attachment_lo_cleanup') IS NULL THEN
    RETURN;
  END IF;
  LOOP
    WITH batch AS (
      DELETE FROM as_message_attachment_lo_cleanup
      WHERE lo IN (SELECT lo FROM as_message_attachment_lo_cleanup LIMIT 1000)
      RETURNING lo)
    SELECT count(lo_unlink(lo)) INTO freed FROM batch;
    COMMIT;
    EXIT WHEN freed = 0;
  END LOOP;
  DROP TABLE as_message_attachment_lo_cleanup;
END $$;
```

Whether an attachment is internal is stored in the new column `internal` of `as_message_attachment`.
`ddl-auto=update` adds it; a database whose schema is managed otherwise needs it added once, before
the application starts, or no attachment can be read:

```sql
ALTER TABLE as_message_attachment ADD COLUMN internal boolean NOT NULL DEFAULT false;
```

### API changes

- `MessageAttachmentService` and `MessageAttachmentDao` gain `deleteInternalBySession(Long)` and
  `deleteInternalByMessage(Long)`. Applications that implement either interface themselves must
  implement them.
- Searches through `MessageAttachmentFilter` never return internal attachments.
- `LlmConfiguration` gains `api`, `reasoningEffort` and `imageDetail`, backed by the new enums
  `OpenAiApi` and `ImageDetail`, and `LlmType` gains `getSupportedContentTypes(OpenAiApi)` and
  `takesToolResultImages(OpenAiApi)`.
- `MessageAttachmentDto` gains `internal`. The previous all-arguments constructor is deprecated for
  removal.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.1.0.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/ai-support-2.3.0) ·
[Getting started](https://docs.appjars.com/ai-support/getting-started/) ·
[Documentation](https://docs.appjars.com/ai-support/overview/) ·
[Pricing](https://www.appjars.com/catalog/ai-support/)

## Activity Log 2.1.1 — 2026-11-19

A patch release that tidies how the UI module is auto-configured.

### Fixes

- The **UI module** now registers its auto-configuration only through `AutoConfiguration.imports`,
  the mechanism Spring Boot 4 reads. The outdated `META-INF/spring.factories` entry is gone, so
  tools that still scan that file find nothing to load from it.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.0.3.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/activity-log-2.1.1) ·
[Getting started](https://docs.appjars.com/activity-log/getting-started/) ·
[Documentation](https://docs.appjars.com/activity-log/overview/) ·
[Pricing](https://www.appjars.com/catalog/activity-log/)

## AI Support 2.2.1 — 2026-10-22

A patch release that finishes the phone experience 2.2.0 began: the system Back button, the session
panes, and notifications.

### On phones

- The **phone's Back button** now closes an open AI Support dialog, confirmation or the chat bubble's
  mobile window before leaving the page. A dialog that guards unsaved changes still asks, a dialog
  opened from another one runs its back action, and a focused field commits its value first. Only the
  layers AI Support registers take part, so the host application's own overlays keep the browser's
  Back.
- **Back returns to the session list** from a session opened by a link or started as a new chat, in
  the chat view and in the inspector, and the inspector's chunk, metadata and tool-call dialogs go
  back to the dialog they came from.
- The chat view now **keeps the pane the user asked for**: a link to a session opens the
  conversation, rotating the phone keeps it, and deleting the open session shows the list.
- The **inspector now shares the chat view's URL and panes**, so opening a session or the list pushes
  one history entry and applying a URL writes none.
- The chat bubble's **mobile window now tracks seen messages**, so the new-messages popover opens and
  the scroll position is kept while messages stream.
- **Notifications stretch across the screen**, sideways phones included, keeping their margin and
  rounded corners — and are unchanged on wider screens.
- The session list button has an accessible name and a tooltip.

### Fixes

- **A session switched to manual stays manual** when a message is recorded. Recording now saves the
  new activity dates onto the stored session instead of the copy the answer started from, so a
  conversation handed to a person is no longer taken back by the assistant.
- The channels view now **shows why a host application rejected a channel**. A host rejects one with
  a backend-core `ServiceException` whose i18n key it translates in its own bundle, and the view
  shows that message as a warning; any other failure is logged and shown as the generic error, so
  technical messages never reach the screen.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.1.0.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/ai-support-2.2.1) ·
[Getting started](https://docs.appjars.com/ai-support/getting-started/) ·
[Documentation](https://docs.appjars.com/ai-support/overview/) ·
[Pricing](https://www.appjars.com/catalog/ai-support/)

## User Profile 2.0.2 — 2026-10-20

A patch release that makes the **redirect to the profile view** reliable for users who have none.

### Fixes

- The redirect is now decided at UI init and forwarded once from a navigation listener, so the
  profile route is no longer rendered into the UI init response — which is what made dialogs and
  virtual lists log unhandled promise rejections and `scrollToIndex` errors on the first navigation.
- The redirect now **runs before access control**, so a login that resumes a saved request to a route
  the user cannot access reaches the profile view instead of the error view.
- An error navigation no longer forwards the redirect, which used to hide the error and fail the
  navigation outright when the denied route was the profile view itself.
- The listener no longer reads the session proxy on every navigation, so a navigation from a
  background thread inside `UI.access` works, and the UI stays serializable.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.0.3.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/user-profile-2.0.2) ·
[Getting started](https://docs.appjars.com/user-profile/getting-started/) ·
[Documentation](https://docs.appjars.com/user-profile/overview/) ·
[Pricing](https://www.appjars.com/catalog/user-profile/)

## Issue Tracker 2.0.3 — 2026-10-20

A patch release, with access control fixes, saved query fixes and a report by version.

### Fixes

- **Access controls are now enforced on every view.** Parent project choices are restricted to
  projects where the user may add subprojects, project creation is gated on the global add-project
  permission, version create and edit actions are hidden on inactive projects, and an import re-reads
  its target project before saving.
- **Saved issue queries** now preserve user filters, read the legacy `-1` placeholder as *me*, and
  keep *me* in the time entry author URL filter.
- The **settings view** is now registered at the configured path, whether
  `appjars.issuetracker.url.views.settings` is given as a segment or as a full path under the root.
- The spent time format on the issue card is aligned with the rest of the application.

### Added

- A **report by version**, with users scoped to the project's active members and unassigned and group
  assignees counted.

### Documentation

- The [developer guide](https://docs.appjars.com/issue-tracker/developer-guide/) now documents the
  configurable properties and describes the user sync events Issue Tracker consumes.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.0.3.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/issue-tracker-2.0.3) ·
[Getting started](https://docs.appjars.com/issue-tracker/getting-started/) ·
[Documentation](https://docs.appjars.com/issue-tracker/overview/) ·
[Pricing](https://www.appjars.com/catalog/issue-tracker/)

## I18N Manager 3.1.0 — 2026-10-20

A feature release that helps translators get **MessageFormat** right before they save.

### Added

- Translation values are now **analyzed as they are edited**, in the grid editor and in the create
  dialog: a malformed pattern or an excessive length is reported as an error, a lone apostrophe in a
  parameterized value as a warning, and a doubled apostrophe without placeholders as a hint.
- The feedback explains **how many placeholders a single apostrophe hides** — the mistake
  MessageFormat itself cannot report, because the apostrophe quotes the rest of the value — and shows
  a **preview with sample values** alongside the count of placeholders in the text.
- **Learn more** now opens a dialog summarising the four rules a translator needs, each with what is
  typed and how it is shown, and links to the MessageFormat Javadoc as the full source. The examples
  are computed by MessageFormat itself, so they cannot drift from the actual behaviour.

### Fixes

- Braces hidden by a lone apostrophe are rejected, quoted braces that cannot be written unquoted are
  accepted, and an unclosed nested brace is reported as an error instead of throwing.
- The feedback popover closes when its field loses focus or is scrolled out of view, and the grid
  editor stays usable around it.
- The translation field keeps its label in the create dialog.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.0.3.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/i18n-manager-3.1.0) ·
[Getting started](https://docs.appjars.com/i18n-manager/getting-started/) ·
[Documentation](https://docs.appjars.com/i18n-manager/overview/) ·
[Pricing](https://www.appjars.com/catalog/i18n-manager/)

## Email Manager 2.1.0 — 2026-10-20

A feature release: **email templates**, a reusable subject and body with named placeholders, applied
to a new email from the compose form.

### Added

- A **template list view** at `em/templates`, with a WYSIWYG editor, an HTML source view, a
  placeholder palette with usage counts and a live preview, laid out for narrow screens.
- An **apply-template action** in the compose form, which renders the template and fills the subject,
  body and HTML flag. The email keeps no reference to the template it came from, and placeholder
  values are asked for when the template is applied.
- Templates are offered in the **best language variant** available when composing.
- **`PlaceholderCatalog`**, an optional SPI: an application publishes one or more beans to offer its
  own placeholder names in every template's palette.
- Two tables, `em_template` and `em_template_placeholder`, and the configuration properties
  `com.appjars.emailmanager.templates.max-body-size`, `max-rendered-size` and `locales`.

### Changed

- The flow artifact now depends on `org.parttio:hugerte-for-flow`, which carries the MIT-licensed
  HugeRTE editor and serves its JavaScript from the application's own `/assets/` path rather than a
  CDN. An application with a custom Spring Security configuration has to permit that path.
- The business artifacts now declare `org.jsoup:jsoup` directly. One sanitising policy is applied
  everywhere email HTML is shown, and it keeps the inline styles HTML email depends on.

### Fixes

- The **email list** is now reachable when no access rule matches its route.
- Template bodies are stored as written, every date type the renderer accepts is formatted, and the
  placeholders of a page of templates are loaded in one query.
- The editor keeps source edits when HTML is switched off, sends its content on change and blur, and
  keeps the last keystrokes when Save follows quickly.

Nothing in 2.0 changes: `EmailDto`, `em_email`, `EmailService` and the `EmailCrudView` constructor
are untouched, so an application that ignores templates sees no difference beyond the two new tables.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.0.3.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/email-manager-2.1.0) ·
[Getting started](https://docs.appjars.com/email-manager/getting-started/) ·
[Documentation](https://docs.appjars.com/email-manager/overview/) ·
[Pricing](https://www.appjars.com/catalog/email-manager/)

## AI Support 2.2.0 — 2026-10-20

A large release. The assistant now reaches beyond the application: the chat bubble can be embedded in
any website, it talks to Anthropic and Gemini models as well as OpenAI and Ollama, and it records,
hears and transcribes voice notes.

### Embedded chat

- The chat bubble is now published as the **`<ai-support-chat>` web component**, so it can be placed
  on any site — a static marketing page included — and answered from the application like any other
  conversation.
- **Web channels** tie each embedding site to an assistant. Only a site with an enabled web channel
  can load the chat, and turning the channel off takes the chat off the site.
- Visitors are anonymous: each browser gets its own cookie and is named `visitor-` plus a short hash.
- The embedded chat is built in the **embedding page's language**, sends the page's context with each
  message, and can be dragged to a corner, which it remembers.
- Hosts can **switch off optional features** and suppress notifications, and the chat works inside a
  shadow root.
- Visitor sessions are purged after a while, with bounds on how many messages a visitor sends and on
  the length of messages and context.
- Setup: serve it from a host on the site's own domain, let `/web-component/**` through the security
  configuration, and have Vaadin scan `com.appjars.aisupport.flow.embed`.
  [Setting up the Embedded Chat](https://docs.appjars.com/ai-support/administrator-features/configure-embedded-chat/)
  has the full procedure.

### Models and providers

- **Anthropic and Gemini models** are now supported, alongside OpenAI, OpenAI-compatible servers and
  Ollama.
- Each LLM now stores **the content types its model accepts**, prefilled from a built-in model
  catalog and editable in the LLM form.
- An LLM's configuration can be **tested from its form**.
- An attachment a model does not accept is now sent as text, or as a note when it cannot be.
- Token estimates now cover OpenAI models the tokenizer does not know.

### Voice notes and transcription

- Users can **record and play voice notes** where the chat offers attachments.
- Audio is **transcribed by the system LLM** for models that do not hear it, and the transcript is
  stored with the attachment, shown under the audio, and used wherever the text of a message is read
  — retrieval, moderation and the session summary.
- Audio is sent in the formats each provider reads, and its tokens are estimated by how long it
  plays.

### Attachments and chat memory

- The chat now accepts **Markdown, CSV and Excel** attachments.
- Documents a model does not read are sent as their text, long PDFs included, with PDF pages capped
  per turn.
- A turn's attachments are **fitted to a token budget**, and the uploader is told when text was cut.
  Administrators are told when a channel attachment could not be fully read.
- The memory budget now defaults to **25,000 tokens**, and a turn the model rejected is kept out of
  the memory.
- Model errors reach the inspector with their reason and **without credentials or quoted secrets**.

### Private messages and session summaries

- Every assistant prompt is now **wrapped in fixed rules**, and private messages are kept out of
  answers everybody sees and out of users' message search.
- Administrators can send **private messages from the chat bubble**, and switch a session between
  automatic and manual mode.
- Session summaries are now generated **in batches** on their own executor, instead of after every
  answer.

### Channels

- Host applications can now **add channel types of their own**, with no persistence code.
- Repeated or concurrent channel messages are kept in one session, a channel is deleted and its
  sessions unlinked in one transaction, and WhatsApp Coexistence echoes are read as the business's
  own messages.
- Replies longer than a channel accepts are sent in parts, a channel is marked failed when its
  provider answers 401 or rejects an upload, and WhatsApp media is streamed so the size limit stops
  large files.

### Administration views on phones

- The administration views, filters, dialogs, content viewer, vector search, inspector and tools
  picker now **fit on phones**, with dialogs shown full screen and a row's hidden columns shown on a
  tap.
- Session and message search results are shown in tabs with their counts, the extra document actions
  are gathered in a menu, and the message input's actions collapse into an overflow menu.

### Fixes

- The embedding store database now defaults to `spring.datasource.url`.
- Enum columns no longer generate CHECK constraints, and the logging backend is left to the host
  application.
- AI Support starts without an application `UserProfilePictureProvider`, and the queries of the
  largest tables are indexed.

### Upgrading

Databases created by earlier versions keep check constraints and a narrow configuration column that
`ddl-auto=update` never changes. Run once, before creating an Anthropic or Gemini LLM, a web channel
or a channel of your own type:

```sql
ALTER TABLE as_llm DROP CONSTRAINT IF EXISTS as_llm_type_check;
ALTER TABLE as_llm_exchange DROP CONSTRAINT IF EXISTS as_llm_exchange_llm_type_check;
ALTER TABLE as_llm ALTER COLUMN configuration TYPE text;
ALTER TABLE as_channel DROP CONSTRAINT IF EXISTS as_channel_channel_type_check;
```

Transcripts are stored in the new `transcript` column of `as_message_attachment`, which
`ddl-auto=update` adds; a schema managed otherwise needs it added once.

- `memory.max-tokens` now defaults to `25000` instead of `10000`. Set it to `10000` to keep the
  previous size, and lower it for a small-context model.
- Answering no longer regenerates the session summary. The chat views request summaries themselves;
  code that adds messages outside them calls `AssistantService.summarizeSession`.
- `ChannelService`, `ChannelDao`, `MessageAttachmentService` and `MessageAttachmentDao` gain methods.
  Applications that implement any of these interfaces themselves must implement them.
- A session open before the upgrade keeps the private messages its memory already holds until it is
  closed. `DELETE FROM as_chat_memory` clears them right away, at the cost of the earlier context of
  those conversations.
- The enum-typed channel accessors and `PromptDto.system` are deprecated; `ChannelDto.getType()`
  returns the type key of every channel.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.1.0.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/ai-support-2.2.0) ·
[Getting started](https://docs.appjars.com/ai-support/getting-started/) ·
[Documentation](https://docs.appjars.com/ai-support/overview/) ·
[Pricing](https://www.appjars.com/catalog/ai-support/)

## User Manager 2.0.2 — 2026-09-29

A patch release that creates the anonymous authority at startup.

### Fixes

- The **anonymous authority** is now created at startup when it is missing, so an installation that
  adopts User Manager over an existing user table has it from the first anonymous visit.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.0.3.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/user-manager-2.0.2) ·
[Getting started](https://docs.appjars.com/user-manager/getting-started/) ·
[Documentation](https://docs.appjars.com/user-manager/overview/) ·
[Pricing](https://www.appjars.com/catalog/user-manager/)

## Process Manager 2.0.1 — 2026-09-29

A patch release, covering listener lifecycle in the process list.

### Fixes

- **Resize listeners** are now released when the process list view detaches.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.0.3.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/process-manager-2.0.1) ·
[Getting started](https://docs.appjars.com/process-manager/getting-started/) ·
[Documentation](https://docs.appjars.com/process-manager/overview/) ·
[Pricing](https://www.appjars.com/catalog/process-manager/)

## Issue Tracker 2.0.2 — 2026-09-29

A patch release, covering uploads, saved filters, project activity and user pickers.

### Fixes

- **File uploads** in custom fields and CSV imports now use the upload handler API, one file at a
  time.
- In the **CSV import**, **Next** is available only while a non-empty file is uploaded, and starting
  another import clears the headers of the previous one.
- Saved queries now keep the values of the **Assignee's group** filter.
- **Project activity** now reads activity timestamps in every type the database driver returns.
- **User pickers** now handle installations without the anonymous user.

### API note

`CustomFieldUploadComponent.setAcceptedFileTypes(String...)` now takes file extensions with their
leading dot, such as `.png`, and raises an `IllegalArgumentException` for a MIME type.
`UserService.findAnonymousUser()` returns `null` when the anonymous user does not exist.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.0.3.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/issue-tracker-2.0.2) ·
[Getting started](https://docs.appjars.com/issue-tracker/getting-started/) ·
[Documentation](https://docs.appjars.com/issue-tracker/overview/) ·
[Pricing](https://www.appjars.com/catalog/issue-tracker/)

## I18N Manager 3.0.1 — 2026-09-29

A patch release, covering listener lifecycle in the views.

### Fixes

- **Resize listeners** are now scoped to the component that registers them and released when it
  detaches.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.0.3.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/i18n-manager-3.0.1) ·
[Getting started](https://docs.appjars.com/i18n-manager/getting-started/) ·
[Documentation](https://docs.appjars.com/i18n-manager/overview/) ·
[Pricing](https://www.appjars.com/catalog/i18n-manager/)

## Email Manager 2.0.2 — 2026-09-29

A patch release that changes who can open the email list.

### Upgrading

The **Emails** view now opens for any authenticated user, and it lists every email. If only some
roles should manage emails, restrict the view through your application's security configuration, for
example with a User Manager access rule on its route.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.0.3.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/email-manager-2.0.2) ·
[Getting started](https://docs.appjars.com/email-manager/getting-started/) ·
[Documentation](https://docs.appjars.com/email-manager/overview/) ·
[Pricing](https://www.appjars.com/catalog/email-manager/)

## Dynamic Menu 2.1.0 — 2026-09-29

A minor release, focused on how the free mode allowance is counted.

### Free mode

- **Separators**, **items without a URL** and **items that open a view of an AppJar** no longer
  count towards the five-item allowance, so it is kept for the entries of your own views.
- **New item** and **Import** stay available at the limit. The item editor and the import dialog
  disable **Save** only when the result would exceed the allowance, and the import projection
  follows the selected strategy.

### Fixes

- The **item editor** now keeps an icon family that the application no longer offers when the item
  is saved.

### API note

`MenuItemService` adds three abstract methods, along with the `FreeLimitStatus` record they use:

- `getFreeLimitStatus()`
- `canSaveWithinFreeLimit(MenuItemDto)`
- `canImportWithinFreeLimit(List<MenuItemDto>, ImportStrategy)`

An application that implements the interface itself must implement them when upgrading.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.0.2.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/dynamic-menu-2.1.0) ·
[Getting started](https://docs.appjars.com/dynamic-menu/getting-started/) ·
[Documentation](https://docs.appjars.com/dynamic-menu/overview/) ·
[Pricing](https://www.appjars.com/catalog/dynamic-menu/)

## Data Query 1.0.1 — 2026-09-29

A patch release, covering REST request tests and the grid export.

### Fixes

- **Test request** now runs in the background, with a loading indicator in the **Request result**
  dialog.
- The **grid export** footer is now opaque on Vaadin 25.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.0.2.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/data-query-1.0.1) ·
[Getting started](https://docs.appjars.com/data-query/getting-started/) ·
[Documentation](https://docs.appjars.com/data-query/overview/) ·
[Pricing](https://www.appjars.com/catalog/data-query/)

## Configuration Manager 2.0.1 — 2026-09-29

A patch release, covering listener lifecycle in the views.

### Fixes

- **Resize listeners** are now scoped to the component that registers them and released when it
  detaches.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.0.3.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/configuration-manager-2.0.1) ·
[Getting started](https://docs.appjars.com/configuration-manager/getting-started/) ·
[Documentation](https://docs.appjars.com/configuration-manager/overview/) ·
[Pricing](https://www.appjars.com/catalog/configuration-manager/)

## AI Support 2.1.0 — 2026-09-29

A minor release. Tools are now assigned per assistant, the chat memory keeps long conversations
within a token budget, and the LLM Inspector shows what tools cost.

### Tools per assistant

Each assistant now receives only the tools assigned to it, from a new **Tools** tab in the assistant
dialog. An administrator can assign a whole class, which includes the tools added to it later, or
individual tools. `appjars.aisupport.tooling.allowedPackages` now bounds which tools can be
assigned.

### Chat memory

- The chat memory is now a **token window with a running summary**: older turns are folded into the
  summary instead of being dropped, so the context of a long conversation survives.
- Compaction runs **in the background** once the answer has been delivered.
- **Attachments** are kept by reference, and the most recent ones stay available as they were sent.
- New `appjars.aisupport.memory.*` properties set the budgets. Their defaults derive from
  `appjars.aisupport.memory.max-tokens`, so one property is enough to resize the memory.
- The summarizer has its own `appjars.aisupport.memory.summarize.timeout`, and
  `com.appjars.aisupport.models.timeout` no longer applies to it.

### LLM Inspector

- Each exchange shows the **tools offered** to the model, the **calls** it made with their arguments
  and results, the tokens the tools cost, and the number of model calls.
- The LLM row shows the model type and name.

### Chat experience

- The **mention list** leads with the role calls, shows each person's name above the username it
  types, and says when more users match.
- The **participant list** shows the username under each name.
- **Mentioning the assistant** in a manual conversation now passes that message to the model.
- The Chat, LLM Inspector, Assistants and LLMs views accept **filters as URL query parameters**, so
  a filtered view can be linked to directly.

### Messaging channels

A message from a contact whose previous session is closed or archived now **opens a new session**,
and the previous one stays as the record of that conversation.

### Fixes

- **Prompt overrides** placed under `/prompts` now apply to background tasks as well when the
  application runs from a Spring Boot jar.

### Upgrading

Tools used to be available to every assistant. Assignments are not created on upgrade, so existing
assistants start with no tools: open each assistant and assign its tools in the **Tools** tab.
**Select all** restores the previous behaviour for that assistant.

### API changes

- `ToolCatalogService` exposes the discovered tools, and `AssistantDto.getToolAssignments()` carries
  the assignments of an assistant as `ToolAssignmentDto` records.
- `UserProfilePictureProvider` adds `getDisplayNameByUsername(String)`, an optional default method
  that supplies the name shown in the mention and participant lists.
- `LlmExchangeDto.getLlmContent()` is deprecated for removal and always returns `null`. Use
  `getLlmId()`, `getLlmName()` and `getLlmType()` to identify the model.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.0.3.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/ai-support-2.1.0) ·
[Getting started](https://docs.appjars.com/ai-support/getting-started/) ·
[Documentation](https://docs.appjars.com/ai-support/overview/) ·
[Pricing](https://www.appjars.com/catalog/ai-support/)

## Activity Log 2.1.0 — 2026-09-29

A minor release, with refinements to the extractor and remover views.

### Extractors and removers

- The **name filter** of the extractor and remover lists now applies when Enter is pressed.
- A failed save now shows its error **next to the affected field**, reports an empty logger or
  detail filter section under its own grid, and scrolls to the first section with an error.

### Fixes

- **Resize listeners** are now scoped to the component that registers them and released when it
  detaches.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer, and appjars-utils 2.0.3.
The backend and service layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/activity-log-2.1.0) ·
[Getting started](https://docs.appjars.com/activity-log/getting-started/) ·
[Documentation](https://docs.appjars.com/activity-log/overview/) ·
[Pricing](https://www.appjars.com/catalog/activity-log/)

## User Profile 2.0.1 — 2026-09-08

A patch release, covering the avatar upload and listener lifecycle in the views.

### Fixes

- **Avatar upload** now uses the upload handler API.
- **Resize listeners** are now scoped to the view that registers them and released when it detaches.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer. The backend and service
layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/user-profile-2.0.1) ·
[Getting started](https://docs.appjars.com/user-profile/getting-started/) ·
[Documentation](https://docs.appjars.com/user-profile/overview/) ·
[Pricing](https://www.appjars.com/catalog/user-profile/)

## User Manager 2.0.1 — 2026-09-08

A patch release, with fixes to the access rule dialog, registration links, and listener lifecycle in
the views.

### Fixes

- The **access rule editing dialog** now keeps its delete button available, whether or not the
  creation dialog was opened earlier in the same session.
- **Registration link conversion** now handles lazy proxies.
- **Resize listeners** are now scoped to the component that registers them — the view in routed
  views, the dialog in the rule dialog, and the row detail layout in the users, groups, rules and
  views lists — and released when it detaches.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer. The backend and service
layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/user-manager-2.0.1) ·
[Getting started](https://docs.appjars.com/user-manager/getting-started/) ·
[Documentation](https://docs.appjars.com/user-manager/overview/) ·
[Pricing](https://www.appjars.com/catalog/user-manager/)

## Issue Tracker 2.0.1 — 2026-09-08

A patch release that tightens listener lifecycle across the views.

### Fixes

- **Resize listeners** are now scoped to the component that registers them and released when it
  detaches.
- **Custom query save listeners** are now owned by each subscriber, registered on attach and removed
  on detach, and kept across saves and cancels, so every attached component is notified of every
  save.

### API note

`CustomQueryDialog.addCustomQuerySaveListener` now returns a `Registration` instead of `void`. Calls
that ignore the result keep compiling; recompile against 2.0.1.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer. The backend and service
layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/issue-tracker-2.0.1) ·
[Getting started](https://docs.appjars.com/issue-tracker/getting-started/) ·
[Documentation](https://docs.appjars.com/issue-tracker/overview/) ·
[Pricing](https://www.appjars.com/catalog/issue-tracker/)

## Email Manager 2.0.1 — 2026-09-08

A patch release, covering attachment uploads and listener lifecycle in the views.

### Fixes

- **Attachment upload** now uses the upload handler API. Each upload is read into a bounded buffer,
  and the retained count and reported MIME type are validated before anything is stored, so an
  invalid or unreadable upload is rejected and no temporary file is left behind.
- **Resize listeners** are now scoped to the view that registers them and released when it detaches.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer. The backend and service
layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/email-manager-2.0.1) ·
[Getting started](https://docs.appjars.com/email-manager/getting-started/) ·
[Documentation](https://docs.appjars.com/email-manager/overview/) ·
[Pricing](https://www.appjars.com/catalog/email-manager/)

## AI Support 2.0.1 — 2026-09-08

A patch release, with fixes to document categories, the chat bubble, and listener lifecycle in the
views.

### Fixes

- Documents assigned to **more than one category** are now retrieved when filtering by any of them.
- The **category metadata backfill** — which repairs the metadata of embeddings uploaded before this
  release — now runs once the application is ready, with its error boundary outside the transaction,
  so a failure is reported without affecting the host application. Its query no longer depends on the
  `?` jsonb operator, which is read as a parameter placeholder in some setups.
- **Embedding metadata storage** is now pinned to `jsonb`, so the embedding store always agrees with
  the entity mapping rather than depending on bean initialization order.
- The **chat bubble** now handles an installation with no assistant configured: the message input
  stays disabled and the send pipeline guards the case.
- **Lazy channel proxies** are now unwrapped before conversion.
- **Resize listeners** are now scoped to the view that registers them and released when it detaches.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer. The backend and service
layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/ai-support-2.0.1) ·
[Getting started](https://docs.appjars.com/ai-support/getting-started/) ·
[Documentation](https://docs.appjars.com/ai-support/overview/) ·
[Pricing](https://www.appjars.com/catalog/ai-support/)

## User Profile 2.0.0 — 2026-08-25

First public release of **User Profile**.

Ready-made views for users to manage their own details, with avatar upload and cropping built in,
plus an administration view for centralised oversight.

Earlier versions of User Profile have been released and are in production use. The version number
continues that history — what is new today is that releases are public.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer. The backend and service
layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/user-profile-2.0.0) ·
[Getting started](https://docs.appjars.com/user-profile/getting-started/) ·
[Documentation](https://docs.appjars.com/user-profile/overview/) ·
[Pricing](https://www.appjars.com/catalog/user-profile/)

## User Manager 2.0.0 — 2026-08-25

First public release of **User Manager**.

The cornerstone of application security: users, roles and hierarchical groups, with granular access
rules protecting views and URLs, plus built-in workflows for registration, password recovery and
security policy enforcement.

Earlier versions of User Manager have been released and are in production use. The version number
continues that history — what is new today is that releases are public.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer. The backend and service
layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/user-manager-2.0.0) ·
[Getting started](https://docs.appjars.com/user-manager/getting-started/) ·
[Documentation](https://docs.appjars.com/user-manager/overview/) ·
[Pricing](https://www.appjars.com/catalog/user-manager/)

## Process Manager 2.0.0 — 2026-08-25

First public release of **Process Manager**.

Orchestrate, schedule and monitor background jobs. Users can trigger a process immediately or
schedule it for later, and every execution is kept with its history.

Earlier versions of Process Manager have been released and are in production use. The version number
continues that history — what is new today is that releases are public.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer. The backend and service
layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/process-manager-2.0.0) ·
[Getting started](https://docs.appjars.com/process-manager/getting-started/) ·
[Documentation](https://docs.appjars.com/process-manager/overview/) ·
[Pricing](https://www.appjars.com/catalog/process-manager/)

## Issue Tracker 2.0.0 — 2026-08-25

First public release of **Issue Tracker**.

Embed a complete issue tracking system inside your own application. Manage projects, tickets, custom
workflows and time tracking without sending users to an external tool, and keep the data in your own
database.

Earlier versions of Issue Tracker have been released and are in production use. The version number
continues that history — what is new today is that releases are public.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer. The backend and service
layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/issue-tracker-2.0.0) ·
[Getting started](https://docs.appjars.com/issue-tracker/getting-started/) ·
[Documentation](https://docs.appjars.com/issue-tracker/overview/) ·
[Pricing](https://www.appjars.com/catalog/issue-tracker/)

## I18N Manager 3.0.0 — 2026-08-25

A major release, built on a reorganisation of the module's public API.

### Locale handling

- The UI locale is now **resolved from the browser's language preferences** on each page load, so a
  visitor sees your application in their own language without any configuration
- **Manual locale controls** are exposed for applications that let users choose explicitly

### Translation workflow

- Scanning for missing keys can now **load them from the parent language**, so a regional variant
  starts from its base language instead of from nothing
- Refinements throughout the language and translation views

### API changes

Flow classes have moved from `com.appjars.i18nmanager.vaadin.*` to `com.appjars.i18nmanager.flow.*`,
aligning I18N Manager with the package layout used across the catalog. **This is the change that
makes 3.0.0 a major release.**

To upgrade, update the imports in your application:

```
com.appjars.i18nmanager.vaadin.  →  com.appjars.i18nmanager.flow.
```

If you list AppJars packages in `vaadin.allowed-packages`, update that entry too.

Alongside the move, the public surface has been tightened: implementation classes are no longer
exposed, and the DTO and serialization contracts are stricter. Applications using the documented API
are unaffected.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer. The backend and service
layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/i18n-manager-3.0.0) ·
[Getting started](https://docs.appjars.com/i18n-manager/getting-started/) ·
[Documentation](https://docs.appjars.com/i18n-manager/overview/) ·
[Pricing](https://www.appjars.com/catalog/i18n-manager/)

## Email Manager 2.0.0 — 2026-08-25

First public release of **Email Manager**.

Decouple writing an email from sending it. Messages are queued in your database, sent asynchronously,
retried automatically when delivery fails, and kept with their full delivery history.

Earlier versions of Email Manager have been released and are in production use. The version number
continues that history — what is new today is that releases are public.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer. The backend and service
layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/email-manager-2.0.0) ·
[Getting started](https://docs.appjars.com/email-manager/getting-started/) ·
[Documentation](https://docs.appjars.com/email-manager/overview/) ·
[Pricing](https://www.appjars.com/catalog/email-manager/)

## Dynamic Menu 2.0.0 — 2026-08-25

First public release of **Dynamic Menu**.

Build multi-level navigation that is defined at runtime rather than hardcoded, with visibility
filtered automatically by each user's permissions.

Earlier versions of Dynamic Menu have been released and are in production use. The version number
continues that history — what is new today is that releases are public.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer. The backend and service
layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/dynamic-menu-2.0.0) ·
[Getting started](https://docs.appjars.com/dynamic-menu/getting-started/) ·
[Documentation](https://docs.appjars.com/dynamic-menu/overview/) ·
[Pricing](https://www.appjars.com/catalog/dynamic-menu/)

## Data Query 1.0.0 — 2026-08-25

First public release of **Data Query**.

Turn stored queries into complete reporting screens without writing Java or redeploying. Define a
query once and Data Query generates the parameter form, the results grid, the charts and the
drill-down navigation — plus dashboards and pixel-accurate PDF reports designed in a visual editor.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer. The backend and service
layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/data-query-1.0.0) ·
[Getting started](https://docs.appjars.com/data-query/getting-started/) ·
[Documentation](https://docs.appjars.com/data-query/overview/) ·
[Pricing](https://www.appjars.com/catalog/data-query/)

## Configuration Manager 2.0.0 — 2026-08-25

First public release of **Configuration Manager**.

Manage global and per-user settings at runtime, without touching a properties file or redeploying.
Every change is recorded with a full audit history of who changed what, and when.

Earlier versions of Configuration Manager have been released and are in production use. The version
number continues that history — what is new today is that releases are public.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer. The backend and service
layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/configuration-manager-2.0.0) ·
[Getting started](https://docs.appjars.com/configuration-manager/getting-started/) ·
[Documentation](https://docs.appjars.com/configuration-manager/overview/) ·
[Pricing](https://www.appjars.com/catalog/configuration-manager/)

## AI Support 2.0.0 — 2026-08-25

A large release. AI Support grows from a chat assistant over your documents into a full support
channel, with messaging integrations, richer retrieval, and prompt management.

### Messaging channels

Conversations no longer have to start inside your application. AI Support now receives and replies to
messages from **WhatsApp**, **Facebook Messenger** and **Instagram**, with attachments supported in
both directions, and every channel managed from a single unified view.

### Documents and retrieval

- **Vector search** over your document library, directly from the documents view
- **Document metadata** — store your own alongside any document, and view what was extracted
- **Chunk templates** for controlling how a document is prepared for retrieval
- **Retrieval detail** captured with each exchange, so you can see which chunks and queries produced
  an answer
- **Token estimates** for documents, messages and prompts

### Prompts

Prompts are now versioned. Every edit is recorded, the full revision history is available from the
prompts view, and previous versions can be reviewed side by side with a diff.

### Chat experience

- **File attachments** in chat, with inline image previews
- **Markdown rendering**, including Mermaid diagrams
- **Mobile layout** and a resizable assistant window
- **Private mode** for messages that stay out of the conversation
- Search that scrolls directly to the matching message
- Live updates across every view as data changes

### Extensibility

- **Tool support**, with automatic scanning of the tools you expose
- **Authentication provider SPI** for plugging in your own identity source
- **Session summaries** through a provider interface, with a default implementation

### Upgrading

This is a major release, and the public API has moved on since 1.0.0. Review the getting started
guide before upgrading, and expect to revisit your configuration.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer. The backend and service
layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/ai-support-2.0.0) ·
[Getting started](https://docs.appjars.com/ai-support/getting-started/) ·
[Documentation](https://docs.appjars.com/ai-support/overview/) ·
[Pricing](https://www.appjars.com/catalog/ai-support/)

## Activity Log 2.0.0 — 2026-08-25

First public release of **Activity Log**.

Turn your application's log stream into a persistent, searchable audit trail. Define extraction rules
to capture the events that matter, give administrators a filterable view over them, and keep the data
bounded with retention policies.

Earlier versions of Activity Log have been released and are in production use. The version number
continues that history — what is new today is that releases are public.

**Requires** Java 21, Spring Boot 4.x, and Vaadin 25.2 for the UI layer. The backend and service
layers of an AppJar do not require Vaadin.

[Release](https://github.com/AppJars/appjars/releases/tag/activity-log-2.0.0) ·
[Getting started](https://docs.appjars.com/activity-log/getting-started/) ·
[Documentation](https://docs.appjars.com/activity-log/overview/) ·
[Pricing](https://www.appjars.com/catalog/activity-log/)

