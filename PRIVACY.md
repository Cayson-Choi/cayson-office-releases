# Cayson Office Privacy

Last updated January 1, 2027

Cayson Office opens, edits and saves documents on your device. You do not
need a Cayson Office account. The project runs no server of its own and
collects no usage analytics or telemetry.

The first part of this page covers the desktop app. For phones and tablets,
see [Cayson Office Mobile](#cayson-office-mobile-android-and-ios).
When a feature sends data to a service, that service's terms and your account
settings govern how it uses the data.

## What leaves your PC

| When                                                                                                                                                                                             | What is sent                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Where it goes                                                                                                                                                                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| You use AI with a connected Claude or Codex subscription (the default)                                                                                                                           | What you typed, the document content the request works on, the files and images you attached, the conversation                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | **Anthropic** (Claude) or **OpenAI** (Codex), under your own account. The app hands the request to the Claude Code or Codex program installed on your PC, and that program sends it with the login you made there                                                                                                                                                 |
| You use AI (the AI panel or **Agent Mode**) with a connected **Google Antigravity** subscription (Settings → AI → Antigravity, decision 0170)                                                    | What you typed, the open document content or project files the session accesses, attached files and images, and the conversation                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | **Google** (Antigravity), under your own Google account via the official unmodified `agy acp` CLI installed on your PC. Under Google terms, its employees and contractors may review what is sent, and Google may use it to improve its products and machine-learning technologies (changeable in Antigravity settings). Confidential material should not be sent |
| You use the AI panel with a connected **GitHub Copilot** plan that you picked yourself (Settings → AI → GitHub Copilot, on trial, decision 0267)                                                 | What you typed, the open document content the AI reads, attached files and images, and the conversation. Documents opened from Google Drive are not sent                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | **GitHub** (Copilot) and the model provider it uses, under your own GitHub account via the official unmodified `copilot` CLI installed on your PC. On individual plans GitHub may use what is sent to train models unless you turn that off in your GitHub settings. Confidential material should not be sent                                                     |
| You use AI with **ChatGPT connected in the app** (Settings → AI → ChatGPT, no program installed)                                                                                                 | What you typed, the document content the request works on, the files and images you attached, the conversation                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | **OpenAI** (ChatGPT), under your own account and plan. The app sends the request itself, from your PC straight to `api.openai.com`, with the sign-in OpenAI gave this app. You sign in at `auth.openai.com` in your browser. The app never sees your password                                                                                                     |
| You use AI with an API-key provider you set up under Settings → AI → Advanced, or a local AI server you added under Settings → AI → Local AI                                                     | The same content. The Local AI card reads the server's model list and tests the model without sending document content; a chat sends the document content and conversation like any other AI request. With an Anthropic key, requests to Anthropic's own address ask it to keep the conversation's opening in its prompt cache, so the next turn is cheaper (Anthropic keeps a cached prefix for a few minutes, for your organization only)                                                                                                                                                                                                                                                                                                                                                                                                     | The company, or your own server, whose key or address you entered. A local AI server is the address you chose on your PC or network; Cayson Office does not operate it and does not send it anywhere else                                                                                                                                                         |
| You send a message in the image editor’s AI panel                                                                                                                                                | Your message, the image dimensions and descriptions of text and shapes you added. A model that can read images also gets a preview of the current image, including visible pen and highlighter strokes. The preview is limited to 1.15 megapixels and omits camera and location metadata                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | The AI provider you chose                                                                                                                                                                                                                                                                                                                                         |
| You use AI beside a voice note, attach one in another AI panel, or Home's Ask AI finds and reads one among your files                                                                            | Besides the message: the length of the note, the speaker names you see, how many paragraphs and about how many characters there are, how many marks and memos, and how far it is written down; and, when the AI reads the note, its text, the times, your marks and memos, and where the recording was interrupted. A note that is attached or found gives only that text, besides its name and place in the file lists described below. Never the sound, and nothing about how a voice sounds                                                                                                                                                                                                                                                                                                                                                  | Wherever the AI you chose runs (the rows above)                                                                                                                                                                                                                                                                                                                   |
| You use AI with a free connection (Settings → AI → Use for free)                                                                                                                                 | The same content                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | **OpenRouter**, which passes it to the company that runs the free model, or **Google** (Gemini). On free plans these companies may use what you send to improve their AI                                                                                                                                                                                          |
| You press Connect in browser on the OpenRouter card                                                                                                                                              | Your browser opens OpenRouter's sign-in page. After you allow access, the app sends OpenRouter the one-time code it got back, to receive a key                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | **OpenRouter**. The app also asks OpenRouter for its list of free models (no key) and, while connected, how many free requests are left today (with your key)                                                                                                                                                                                                     |
| You paste a Gemini key and press Connect                                                                                                                                                         | The key, to check it by listing models (no free requests are used)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | **Google** (`generativelanguage.googleapis.com`)                                                                                                                                                                                                                                                                                                                  |
| You turn on Solar Free and use it (Settings → AI → Use for free, the first-run guide, or the first-send question)                                                                                | Your conversation (what you typed and the document content the request works on), the app install token, and your connection information (IP address)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | **Upstage**. Upstage keeps the conversations (1 year) only if you ticked both optional consents; otherwise it does not store them. Upstage keeps the connection information, the install token and service usage records for 1 year                                                                                                                               |
| You paste an Upstage API key on the Solar Free card and press Connect                                                                                                                            | The key, to check it by listing models (no model is called)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | **Upstage**                                                                                                                                                                                                                                                                                                                                                       |
| The app starts, you save a new key for an API-key provider (Settings → AI → Advanced, or a free connection), or the app has stayed open for a day since it last asked                            | The key, to ask that provider which models it offers to the key (no model is called, nothing you wrote is sent, and it costs nothing). Only providers that have a key are asked: once per start, again when the key changes, and once a day while the app stays open. The same answer tells the app which thinking-effort levels each model takes; for xAI the app also reads its full model list for that                                                                                                                                                                                                                                                                                                                                                                                                                                      | **The provider that key belongs to**, at the same address the chat uses                                                                                                                                                                                                                                                                                           |
| You start **AI page reading** in the PDF editor and confirm it                                                                                                                                   | An image of each page you chose, one page per request, with the reading instruction                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | The AI provider in use, as for chat                                                                                                                                                                                                                                                                                                                               |
| You start **Translate Document** in the PDF editor and confirm it                                                                                                                                | The whole text of the pages you chose (the whole document by default), in batches; link addresses stay on your PC                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | The AI provider in use, as for chat                                                                                                                                                                                                                                                                                                                               |
| In the PDF editor you ask for an **AI explanation** or **AI translation** of selected text (the `E` or `T` key, the chips under **Ask AI**, or **Regenerate** on a passage card)                 | The selected passage, up to 1,500 characters of the text around it on the same page, and the document title, once                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | The AI provider in use, as for chat                                                                                                                                                                                                                                                                                                                               |
| In the PDF editor's **Translation side by side** view you press **Translate this page**, **Translate the rest** or **Translate again** on a paragraph                                            | The text of that page's untranslated paragraphs, or of that one paragraph, as for document translation; link addresses stay on your PC. With a subscription one press sends it; on a route billed by usage the app asks once per tab first                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | The AI provider in use, as for chat                                                                                                                                                                                                                                                                                                                               |
| You start **AI highlights** in the PDF editor and confirm it                                                                                                                                     | The text of the pages you chose, in batches, with each paragraph's identifier and the category names                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | The AI provider in use, as for chat                                                                                                                                                                                                                                                                                                                               |
| You press **Create overview** (or **Regenerate**) in the PDF editor's AI panel                                                                                                                   | The text of the whole document (pages read by AI as read); a long document goes in parts after you confirm, followed by the partial summaries once more to combine them                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | The AI provider in use, as for chat                                                                                                                                                                                                                                                                                                                               |
| You press **Fill with AI** in the EPUB conversion window                                                                                                                                         | The text of the first pages (3 to at most 12 pages, up to 12,000 characters), once                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | The AI provider in use, as for chat                                                                                                                                                                                                                                                                                                                               |
| You start **Translate book** in the EPUB editor and confirm it                                                                                                                                   | The text of the chapters you chose (every chapter by default) with the book's title and table of contents labels, in batches; link addresses and pictures stay on your PC                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | The AI provider in use, as for chat                                                                                                                                                                                                                                                                                                                               |
| A terminal command or an MCP client runs `pdf ai-read`, `pdf translate` or `epub translate` (the MCP tools `pdf_ai_read`, `pdf_translate`, `epub_translate`) with `--yes`                        | The same as AI page reading, document translation or book translation above                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | The AI provider chosen for chat; a subscription only if you allowed automatic requests to use one, and a route billed by usage only with `--allow-paid`                                                                                                                                                                                                           |
| You send any request to AI from an AI panel while some skills are set to **AI decides** (Settings → Skills)                                                                                      | The list of those skills (in an editor, only the ones set for that editor), with every request: each one's identifier (where it is from and its name), title and description (up to 300 characters; past the first 100 skills, identifier and title only). Their text is not sent until it is used (next row)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | The AI provider that chat uses, as for chat                                                                                                                                                                                                                                                                                                                       |
| You call a skill with `/` or `$` in an AI panel, or the AI uses a skill that is turned on                                                                                                        | The skill's text (its `SKILL.md` and the list of its files), and any text file of the skill the AI reads; script files are never run in the AI panel                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | The AI provider that chat uses, as for chat                                                                                                                                                                                                                                                                                                                       |
| You attach files or documents in an AI panel (from this PC, Google Drive, **Attach from Cayson Office documents**, or by typing `@` in the input)                                                | The attachment list with each attachment's file name, type and size, and an attachment's text when the AI reads it. When two attachments share a file name, the name of the folder each one sits in directly is added to its line (that one folder name only, never the full path; nothing for the app's own Drive copy folders)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | The AI provider that chat uses, as for chat                                                                                                                                                                                                                                                                                                                       |
| You pick a **project** (a folder on your PC) under an AI panel's input, or ask in a project's own tab, and send a request                                                                        | With every request: the project's name, its instructions, memory and shared content (unless you chose **Use without instructions**), the `AGENTS.md` and `CLAUDE.md` at the top of the folder as instructions too (on by default; turn off **Also read AGENTS.md and CLAUDE.md at the top of the folder as instructions** in the project's settings), and a list of the folder's files (path inside the folder, type, date changed; up to 500). When the AI searches the folder, every file found with its path and a short excerpt of its text from the home search index (no excerpt of a document open with unsaved changes). When the AI reads a file of the folder, that file's text, read the same way as an attachment (parts hidden from AI stay hidden). The contents of other files are not sent unless the AI searches or reads them | The AI provider that chat uses, as for chat                                                                                                                                                                                                                                                                                                                       |
| You add a skill from a GitHub link (Settings → Skills → Add), confirm an install the agent proposes, or press **Check for updates** on a skill installed from GitHub                             | Requests for the public repository's current commit and an archive of it; no cookies and no sign-in data                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | **GitHub** (`github.com`, `api.github.com` and `codeload.github.com` only)                                                                                                                                                                                                                                                                                        |
| You press "Make" in the "Make a new document" window                                                                                                                                             | What you typed (or the default request) and the files listed as material                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | The AI provider in use, through the new document's AI panel like any request there. "Convert without AI" sends nothing                                                                                                                                                                                                                                            |
| The AI, or the `caysonoffice search` command, searches the web or looks for images                                                                                                               | The search query                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | By default **Parallel**'s free search and **DuckDuckGo**, no key needed. If you chose a key-based search provider under Advanced (Serper, Serply, Tavily, Parallel, Exa or Firecrawl), that provider instead                                                                                                                                                      |
| In the Hangul editor, you use AI bibliography tools (`list_references`, `audit_citations`, `insert_citation`, `insert_bibliography`, `refresh_bibliography`, `switch_citation_style`)            | Relevant entries from your local reference library (`hwp-bibliography.json`: title, authors, year, container, tags, DOI, URL, and memo) needed for that AI request, just like chat and document content                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | The AI provider in use, as for chat                                                                                                                                                                                                                                                                                                                               |
| In the Hangul editor, you ask the AI to search for references (`search_references`, gated by **Let AI use internet tools**)                                                                      | The search query. Returned results go back into the conversation for the AI provider and are saved locally as **Unverified** candidates with the source URL in memo until you review and verify them                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | The configured web search provider (by default **Parallel**'s free search and **DuckDuckGo**, or the key-based search provider you chose), and the AI provider in use for the returned search results                                                                                                                                                             |
| In the Hangul editor, you press **Write with AI** in the Macro Editor                                                                                                                            | Only the task description you typed and the macro language/API reference (never the open document's content). The returned script draft is placed in the editor text box only and is never automatically saved or run                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | The AI provider in use, as for chat                                                                                                                                                                                                                                                                                                                               |
| A picture found by a search, or one the AI or an MCP client inserts by address, is put in your document                                                                                          | A download request for that picture                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | The website that hosts the picture                                                                                                                                                                                                                                                                                                                                |
| In the mind map's link dialog, you tick **Fetch the preview picture and title** and press OK                                                                                                     | A request for that web page (only its first part is read), then one for the picture the page names. No cookies are sent. The picture is kept inside the map file, so the page is not asked again when the map is opened                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | The site of that address, and the site that serves the picture it names                                                                                                                                                                                                                                                                                           |
| You press a web page's link that opens documents in Cayson Office (`caysonoffice://open`), and press **Open** in the question the app shows                                                      | An ordinary download request for each address listed in the question. No cookies are sent. Nothing is requested when you cancel. The documents are saved in your default save folder; on Windows they carry the usual "downloaded from the web" mark, without the address                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | The sites serving the files you approved                                                                                                                                                                                                                                                                                                                          |
| In the whiteboard's link card dialog, you tick **Fetch preview image and title** (off by default) and add the card                                                                               | A single request for that web page (metadata only, no cookies, private/loopback addresses blocked), then one for the preview image it names. The raster image is embedded inside the `.whiteboard` file so opening, editing, exporting, or printing the whiteboard never contacts the site again                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | The site of that address, and the site that serves the preview image it names                                                                                                                                                                                                                                                                                     |
| The AI, or the `caysonoffice read-url` command, reads a web page by address                                                                                                                      | A request for that address. The page text comes back and, in a chat, becomes part of the conversation. For a GitHub `blob` address the app reads the raw file; on a private repository it sends the read-only GitHub token                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | The website you named (for GitHub, `github.com`, `raw.githubusercontent.com` or `api.github.com`); the token only to **GitHub** (`api.github.com`). In a chat, the page text then goes to the AI provider in use, as for chat                                                                                                                                     |
| An image is generated                                                                                                                                                                            | The description of the image, and any reference pictures the AI passed for an edit (for example a picture to remove the background from; in the image editor, the part of the open picture to repaint with what surrounds it, without camera data). Only the pictures the AI named are sent. ChatGPT connected in the app cannot make pictures (OpenAI does not allow it), so nothing goes there                                                                                                                                                                                                                                                                                                                                                                                                                                                | **OpenAI** through the Codex program (the default), or **Google** through the Antigravity program, under your own account and plan; or the image provider whose key you entered                                                                                                                                                                                   |
| The AI is asked to look at a picture (one you attached, or one in the open document), a video or a sound file                                                                                    | That picture, video or sound file, and the question about it                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Pictures: the AI provider in use, or the key-based analysis provider you chose. Video and sound: only a key-based provider that can analyse video                                                                                                                                                                                                                 |
| The installed app checks for a new version (at launch and every few hours, unless **Check for updates automatically** is off in Settings → About; always when you choose **Check for updates…**) | An ordinary request for the public release list; a new installer is downloaded when you accept an update                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | **GitHub** (the releases of `Cayson-Choi/cayson-office-releases`)                                                                                                                                                                                                                                                                                                 |
| You press **See each step on screen** under the AI connect guide (shown while no AI is connected), or the guide link under Settings → Integrations                                               | Nothing from the app. Your browser opens a help page (`connect.md` or `agents.md`) in the app's public GitHub repository; the app adds only which way to connect you had picked, as the page section                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | **GitHub** (`github.com/Cayson-Choi/cayson-office-releases`), in your browser                                                                                                                                                                                                                                                                                     |
| You set up an image upload host in the Markdown editor                                                                                                                                           | The pictures you paste or drop into a Markdown document                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | The host you configured: S3-compatible storage, SM.MS, or a GitHub repository. Nothing is uploaded when no host is configured; pictures are kept next to the document                                                                                                                                                                                             |
| You switched on reranking for the home screen's file search (off by default)                                                                                                                     | The search query and excerpts of the top 20 local matches                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | The reranking service you chose and entered a key for                                                                                                                                                                                                                                                                                                             |
| You connect Google Drive under Settings → Integrations                                                                                                                                           | Your browser opens Google's sign-in page. After you allow access, the app sends Google the one-time code it got back, with the app's own client identifier, to receive a sign-in token; while connected, the app renews that token with Google                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | **Google** (`accounts.google.com`, `oauth2.googleapis.com`)                                                                                                                                                                                                                                                                                                       |
| You press **Choose from Google Drive** on the home screen, or look at or search the files you chose                                                                                              | Google's file picker opens in your browser; the ids of the files you choose come back to this PC. Your search words, among the files you chose; a file you open is downloaded to this PC                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | **Google** (`accounts.google.com`, Drive at `www.googleapis.com`), under your account                                                                                                                                                                                                                                                                             |
| You save a document you opened from Google Drive                                                                                                                                                 | The saved file, to replace that Drive file, or as a new file beside it (a copy you chose, or the Office file made next to a Google document)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | **Google** Drive, under your account                                                                                                                                                                                                                                                                                                                              |
| The AI searches or reads the Drive files you chose (Settings → Integrations → **Let the AI find and read files in Drive**, on once you connect)                                                  | To Google: the AI's search words, and the files it reads, which are downloaded. To the AI provider: the list of files found and the text of the files read; parts hidden from AI stay hidden. The Drive restrictions below apply                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | **Google**, and the AI provider in use, as for chat                                                                                                                                                                                                                                                                                                               |
| You press **Attach from Google Drive** in an editor's AI panel and choose files                                                                                                                  | Google's file picker opens in your browser; the files you choose (up to 20) are downloaded to this PC. When you send the message, they go to the AI provider like any attached file. The Drive restrictions below apply                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | **Google**, then the AI provider in use, as for chat                                                                                                                                                                                                                                                                                                              |
| You disconnect Google Drive                                                                                                                                                                      | A request to revoke the app's access                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | **Google** (`oauth2.googleapis.com`)                                                                                                                                                                                                                                                                                                                              |
| You add a WebDAV server under Settings → Integrations                                                                                                                                            | The server address, user name and password you typed, as the server's Basic or Digest sign-in, to check the connection and again with each later request. An `http://` address sends them readable on the network, so the app asks you to confirm that first                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | **The WebDAV server you entered**                                                                                                                                                                                                                                                                                                                                 |
| You browse a WebDAV server on the home screen, or open a file from it                                                                                                                            | Folder listing requests, and the file you open, which is downloaded to this PC                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | **The WebDAV server you entered**                                                                                                                                                                                                                                                                                                                                 |
| You save a document you opened from a WebDAV server                                                                                                                                              | The saved file, to replace that file (only if it has not changed on the server since you opened it), or as a new file beside it (a copy you chose)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | **The WebDAV server you entered**                                                                                                                                                                                                                                                                                                                                 |
| You start a session in the **Agent** window and send it a message                                                                                                                                | What you typed, and whatever the program reads while it works: files in the project folder you chose (as they are on disk, hidden parts included), output of commands you allowed, documents open in the app that it reads through the app (hidden parts as their labels), and the skills it was given (the ones turned on in Settings → Skills and those in the project folder): the name and description of each with every message, and the text of those it reads. Commands you allow can also reach other websites on their own (Claude Code; Codex runs them without internet unless you turned on **Internet access for commands** for that project folder)                                                                                                                                                                              | **Anthropic** (Claude Code), **OpenAI** (Codex) or **Google** (Antigravity), under your own account, as for chat                                                                                                                                                                                                                                                  |
| In the **Agent** window, Claude Code searches the web or reads a web page (it asks you first), or Codex searches the web (**Saved results** by default; **Live** or **Off** per project folder)  | The search query; for a page read, a request for that address                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | The search goes through **Anthropic** (Claude Code) or **OpenAI** (Codex); a page read goes to that page's site                                                                                                                                                                                                                                                   |
| You add an MCP server under Settings → Integrations → **MCP servers** and press **Check connection**, or an AI window first uses that server after the app starts                                | The app's name and version and a request for the server's tool list and its guidance text. A server by address also gets the key or headers you entered, or the sign-in token the app holds for it                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | **The server you added** (its address), or, for a server on this PC, the program the app starts on this PC                                                                                                                                                                                                                                                        |
| You press **Sign in with the browser** on an MCP server                                                                                                                                          | Your browser opens that server's sign-in page. The app asks the server where to sign in, registers itself there as a client each time (unless you entered a client ID), and sends the one-time code it got back to receive a sign-in token; while signed in, the app renews that token with the same sign-in service                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | **The sign-in service the server names**                                                                                                                                                                                                                                                                                                                          |
| The AI in an editor's AI window, Home's Ask AI or the Agent window calls a tool of an MCP server you added (after you allowed it, or at once for a tool set to **Always allow**)                 | What the AI wrote for that call. It can include content from the open document, attachments, files and earlier answers; parts hidden from AI stay hidden as their labels. What the server returns then goes to the AI provider in use, as for chat                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | **The server you added**; for a server on this PC, the program on this PC, which may itself reach other sites                                                                                                                                                                                                                                                     |
| You remove an MCP server you signed in to                                                                                                                                                        | A request to end the sign-in, if the server's sign-in service offers one                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | **The sign-in service the server names**                                                                                                                                                                                                                                                                                                                          |
| You press **Add** beside the video editor (Settings → Editors and AI; on trial, not in released versions)                                                                                        | A download request for the video editor's files, at the version fixed in this app version                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | This project's releases on GitHub (`github.com`)                                                                                                                                                                                                                                                                                                                  |
| You press **Download** when a server on this PC needs Node.js, uv or Python that this PC does not have, or a newer app version needs a newer copy of one you downloaded before                   | A download request for that program, at the version fixed in this app version                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | **Node.js** (`nodejs.org`), **uv** releases on GitHub (`github.com/astral-sh/uv`), and for Python the builds uv itself downloads (python-build-standalone, published on GitHub)                                                                                                                                                                                   |
| You agree to download models for voice notes or video captions (the video editor is still in testing)                                                                                            | Requests for the speech model (386 MB) and, for voice notes, the speaker separation model (109 MB). The app checks each download against its expected SHA-256. It transcribes on your PC without sending audio or text                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | **Hugging Face** (`huggingface.co/handy-computer` and its download servers). Retries use the same source.                                                                                                                                                                                                                                                         |
| You connect **Notion** or **Canva** under Settings → Integrations, or attach Notion pages from an editor's AI panel                                                                              | OAuth browser sign-in with Notion (`mcp.notion.com/mcp`) or Canva (`mcp.canva.com/mcp`). During chat or Notion page attach, search queries and selected text go to that service; returned page text enters the chat (or is saved as temporary `.md` snapshots in `<temp>/caysonoffice-notion-attach/` cleaned up after 7 days) and goes to the AI provider in use                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | **Notion** or **Canva**, and the AI provider in use, as for chat                                                                                                                                                                                                                                                                                                  |
| You connect an **Obsidian Vault** under Settings → Integrations or attach notes from it                                                                                                          | Nothing goes to Obsidian or any external server for vault indexing or file access: Cayson Office reads and edits local `.md` notes directly on your PC and creates no extra files inside your vault. Only the note titles/text returned to an AI chat (with Markdown hiding marks honoured on reads) go to the AI provider in use                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Your PC only for vault access; the AI provider in use for note content used in AI chat                                                                                                                                                                                                                                                                            |
| You connect **Korean Law MCP** or **kordoc MCP** under Settings → Integrations (after reviewing and allowing the local command)                                                                  | Korean Law MCP sends your `LAW_OC` identifier and law search queries to Korea's National Law Information Center API (`open.law.go.kr`). kordoc MCP runs locally on your PC and reads/writes HWP/HWPX files directly on disk (editor hiding marks do not apply to files read directly by kordoc); returned text goes to the AI provider in use                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | **Korean National Law Information Center** (`open.law.go.kr`) for Korean Law MCP; your PC for kordoc MCP; and the AI provider in use for returned results                                                                                                                                                                                                         |

**Antigravity.** Under Google's [Antigravity terms](https://antigravity.google/terms/), Google employees and contractors may access and review your Interactions, and Google may use them to improve its products and machine-learning technologies, so do not send confidential material. You can change the improvement choice in Antigravity settings (Settings → Account → **Enable Telemetry**, or `/config` in the Antigravity CLI; it is saved with your Google account); Google still uses the data to provide the service, process feedback and keep it safe. Antigravity is for ages 18 and over. Runs from this app do not spend Google AI credits (`useG1Credits` is off).

**GitHub Copilot.** The app starts the Copilot CLI you installed and never reads its sign-in; when you are signed in to the GitHub CLI, the Copilot CLI may use that sign-in. Each request spends the AI credits of your Copilot plan. When your account is set to go on past its allowance for money, the app asks you before using it. On individual plans, GitHub may use your interactions to train models unless you turn that off in your GitHub Copilot settings. The app turns the program's memory off.

Every one of these is a direct connection, so the receiving service sees your
public IP address, as any website you visit does.

For which editors and requests respect marks that hide content from AI,
see [How far hiding reaches](#how-far-hiding-reaches).

The diagram editor (draw.io files: `.drawio`, `.dio`, `.drawio.svg`,
`.drawio.png`, and Visio `.vsdx` files it imports) sends nothing off your PC
by itself. The draw.io editor inside the tab runs from files shipped with the
app, with its cloud storage, web fonts, export server, plugins and its own AI
turned off, and the tab refuses every request that would leave the PC.
Pictures or fonts that a diagram points to on the internet are not loaded,
and importing a Visio file happens on your PC. When you use the diagram's AI
panel, the provider you chose receives the diagram as a text table (the
pages, and for each shape and connector its id, text, shape name, position
and connections, plus the ids of the shapes you have selected), like the
document content of any other editor. The diagram is not sent as a picture.
The same text table is what other editors' AI panels receive when you attach
a diagram or pick it with `@`.

The DWG and DXF viewer opens drawings locally, in read-only mode. It does
not upload drawings to a conversion service.

The image editor opens, edits, saves and prints images on your PC. A model
bundled with the app locates faces locally without identifying people or
keeping a record of the faces. By default, saving an image keeps its camera
and location metadata. You can choose to omit them. When you cover faces in
a batch of images, the default is to omit this metadata. You can choose to
keep it. The table above describes what the AI panel and other network
features send.

The **PDF tools** window runs locally on your PC without AI and never sends
files to any service. One narrow exception matches normal editor PDF export:
when **Documents to PDF** or mixed-file **Merge PDF** converts a local HTML or
Markdown file that embeds remote `http://` or `https://` image URLs, the
hidden exporter window may fetch those referenced image URLs while rendering
the PDF.

When a local AI server's address is not this PC or a private-network IP
address, the Local AI card says where documents go: over `http://` it warns
that they are sent without encryption, and for a public IP address over
`https://` it notes that they are sent to that server. It only tells you; the
address is saved either way.

## Solar Free

Solar Free is a free AI run by **Upstage**, with no sign-in and no API key. It
is off until you turn it on under **Settings → AI**, and it is used only while
it is on and chosen as the AI. No other connection switches to it by itself.

- **When you turn it on**, the app asks Upstage's service once for an
  installation token. If the service asks for a proof of work, your PC
  computes it locally first. The token is kept in the app's data folder
  (`free-partner-token.json`), sealed the same way as API keys, and only the
  part of the app that sends requests reads it. It never appears in a window,
  a log or an error report. Turning Solar Free off keeps the token, so turning
  it on again does not ask for a new one.
- **Before you start**, every screen that turns it on (Settings, the first-run
  guide, the question on your first request) shows Upstage's notice and the
  two optional consents above its start button, and says that pressing that
  button accepts Upstage's Terms of Service
  (<https://www.upstage.ai/terms-of-service>). It also says that Solar Free is only
  for people aged 14 or over. Use under 14 needs the consent of a legal
  guardian. The app shows this and does not ask for your age.
- **Collected automatically by Upstage (a notice, not a consent):** connection
  information (IP), the app install token, and service usage records, for
  Solar Free authentication, managing the usage limit and preventing misuse,
  kept for 1 year. See Upstage's privacy policy
  (<https://www.upstage.ai/privacy-policy>). Once Solar Free is on, the notice
  stays in its card, folded.
- **When you use it**, the same content as any AI request goes to Upstage over
  HTTPS: your conversation, the parts of the document the request works on,
  and the token. Pictures are not sent on this path. Without the optional
  consents below, Upstage uses the conversation only to produce the answer
  and does not store it.
- **Only if you agree: Upstage may store your conversations.** Two optional
  boxes, both unticked at first, with a box that ticks both; starting never
  needs them. Your conversations are stored only with both ticked; then each
  Solar Free chat request carries the header `X-Data-Collection: allow`.
  Without both, no such header is sent at all. The quota check below never
  carries it.
  - [Optional] 1. Consent to the use of conversations: your conversations
    (requests and responses) are stored and used for service diagnosis, model
    evaluation and model training, for 1 year. Models the conversations were
    used to train are not deleted. See article 22 of Upstage's Terms of
    Service.
  - [Optional] 2. Consent to the collection and use of personal information:
    the personal information in your conversations, for service diagnosis,
    model evaluation and model training, for 1 year. Personal information such
    as phone numbers and email addresses is masked before it is stored.
  - You may refuse either; refusing does not limit your use of Solar Free. You
    can turn them off in Settings at any time: from then on nothing is stored,
    and the stored original data is deleted after 5 days.
  - **When you untick a box after both were ticked**, the app tells Upstage
    once that you withdrew (`POST /v1/data-collection/withdrawals`, with the
    install token and nothing else). This request uses none of today's free
    conversations. If it cannot be sent (no network, a server error), the app
    remembers it in its settings file and sends it again at the next start or
    before the next Solar Free request, until Upstage takes it. Nothing is sent
    if you never ticked both, if Solar Free never had a token, or when you
    only turn Solar Free off. The card then says that nothing is stored from
    now on and that the stored original data will be deleted in 5 days; while
    both are ticked it shows the day you agreed.
  - If the consent wording changes, earlier ticks no longer count: the boxes
    show unticked and nothing is stored until you tick them again.
  - While both consents are on, Google Drive files are not sent to Solar Free
    (see Google Drive below): attaching from Drive and the AI's Drive reading
    do not run, and a request from a document opened from Drive is refused.
    Turning either consent off allows them again from the next request.
  - The boxes ticked on a start screen are the same ones Settings shows. The
    app's settings file keeps the choice (`freePartnerDataConsent`: the two
    boxes, the version of the wording, when a box was last ticked and last
    unticked). It is never sent anywhere else and never applies to your own
    Upstage key.
- **Your own Upstage key.** When today's free conversations are used up, or in
  Settings, you can paste an Upstage API key of your own. The app checks it by
  asking Upstage for its list of models (no model is called), then saves it
  like any other API key and uses it as the AI in use. Requests on it go to
  Upstage under your own account and are billed to it. Disconnecting the key
  removes it and goes back to Solar Free.
- **What the service sees about your connection:** like any web service, it
  sees the address you connect from. It uses that address to tell the country
  and whether the network is a cloud or hosting network, and to count use per
  network.
- **What the app asks besides requests:** today's remaining free conversations
  (`GET /v1/quota`, with the token) when the app starts with Solar Free on and
  when you open Settings. Each answer also reports the remaining count.
- **Nothing is sent while it is off**, and nothing is sent while AI features
  are turned off in the app.

## How far hiding reaches

The desktop Word, PowerPoint, Markdown and HTML editors let you hide parts of a document
from AI. The mark is saved in the file, and it is honoured:

- in that editor's own AI panel;
- when the file is read inside the app as material for something else: as an
  attachment in another editor's AI panel, by the home screen's Ask (its
  reads and its search excerpts), in the home screen's search index and the
  excerpts sent for reranking, as material for "Make a new document", and
  by "Convert without AI". A hidden part is read as its label (`{{label}}`),
  hidden text cannot be found by the home screen's search, and a file whose
  marks cannot be processed is not read at all;
- a file open in a tab with unsaved changes is not read for any of these
  until you save it, because a new mark only reaches the file on save.

It does **not** reach:

- **The terminal command, its MCP server and the app's own MCP server.**
  `caysonoffice` commands and MCP tools read Word, PowerPoint, Markdown and HTML
  files as written, hidden parts included. What an agent does with that text is
  up to the agent you run.
- **Agent mode.** The program reads files of the project folder straight from
  disk, so hidden parts of those files are sent as they are; so is anything a
  command you allowed reads. Only documents open in the app, read through the
  app's own tools, show hidden parts as their labels, and a PowerPoint
  document with hidden parts is not edited by the agent. The Agent window
  says this before your first session.
- **kordoc MCP and Notion attachments.** kordoc MCP reads local HWP/HWPX files
  directly on disk without editor hiding marks. Notion pages attached from
  Notion are saved as temporary `.md` snapshots under
  `<temp>/caysonoffice-notion-attach/` (cleaned up after 7 days) without editor
  hiding marks. By contrast, built-in **Obsidian Vault** note reads pass
  through the app's file reader and honour Markdown hiding marks.
- **Word text whose border is gone.** Microsoft Word deletes the mark and its
  label when it saves a document, but keeps the violet border around the words.
  The app takes that border as the mark and sends `{{private}}` instead of your
  label. The words are no longer hidden if the border is removed in Word, or if
  they already had a border of their own when you hid them: that one is not
  violet, and nothing else is left after Word has saved the file. Hidden words
  that you copy in Word and paste into the app arrive without the border too.
  Hide them again before you use AI.
- **Three known faults where a mark is lost or not read.** These apply until
  they are fixed:
  - In the PowerPoint editor, if you hide a piece of text that has no
    character formatting of its own, it can be saved without the mark. It
    looks hidden in the open tab, but once you reopen the file, or the file
    is read elsewhere in the app (attachment, Ask, search index, "Make"),
    the text is visible and can be sent to an AI provider.
  - In the Markdown editor, if a part you hide contains inline code, the code
    is saved outside the hidden part. After reopening, or when the file is
    read elsewhere in the app, that code is visible and can be sent to an AI
    provider.
  - A saved source file can contain literal Markdown hiding marks. This applies to TXT, TEXT, LOG, INI, CFG, CONF, JSON, XML, SRT, SMI and SMIL. In source view the editor can show the marked text to its own AI panel. The shared attachment and search readers apply Markdown masking when reading these files. Check the source before sending it.

Desktop versions up to 0.16.1 and mobile versions up to 1.3.1 could send hidden
Word text to an AI provider after Microsoft Word had saved the document, or
after hidden text had been copied, moved or edited around and then saved. The
desktop versions also sent hidden text in captions, tables of contents, text
boxes, formulas, phonetic guides and some document fields.

Three more things can cause network traffic that is not a request made by the
app's own features:

- **Install and Sign in buttons.** On Windows, Install opens a visible terminal
  and runs the vendor's installation command. Claude Code and Antigravity use
  installers from `claude.ai` and `antigravity.google`. Codex and GitHub
  Copilot use Windows Package Manager. Sign in starts the program's own
  sign-in flow in your browser.
- **Claude Code, Codex, Antigravity and GitHub Copilot.** These are separate
  programs. Their own terms and privacy policies govern what they exchange
  with their providers.
- **Documents that point at online content.** An HTML document is a web page:
  when it is shown, it loads whatever online resources its own code refers
  to. Exporting a Markdown document that contains pictures by web address
  downloads those pictures from where they are hosted. The spell checker of
  the Word and Excel editors is the one built into the app's browser engine,
  which may download dictionary files from a Google server.

## What Cayson Office never does

- The app collects no launch counts or file statistics. To tell which PC
  wrote a project chat, it makes a random value for each installation and
  writes it to `app-settings.json` and project chat files. If you share or
  sync a project folder, the value goes with it. Solar Free uses a separate
  install token, as described above.
- The app never reads, copies or stores the credentials used by Claude Code,
  Codex, Antigravity or GitHub Copilot. Each program manages its own login.
  If you connect ChatGPT directly on desktop, you sign in on OpenAI's page
  in your browser. OpenAI issues a separate token for this app. Disconnecting
  it leaves the other programs signed in.
- When it asks those programs whether you are signed in, it keeps only the
  program's version, the kind of login (subscription or billed by usage) and
  the plan name. The account e-mail address the programs report is shown on
  the connection card under Settings → AI and nowhere else, so you can see
  which account is signed in. It is held in memory while the app runs and is
  never stored: not in a settings file, a log or a record, and not in the
  output of a terminal command or an MCP tool. The organisation name the
  programs report is discarded.
- The connection card can sign the vendor's program out, or sign it in with
  another account. Both run the vendor's own command and apply to that
  program on the whole PC, so the app asks you first. It still never sees the
  login itself.
- It asks those programs which models they offer, to show their real names in
  the model list. That question goes to the program on your PC; it is not an
  AI request and sends none of your content.
- It never moves your AI chat to a connection that costs money on its own.
  API-key providers, and a Claude or Codex login that is billed by usage, are
  used only after you choose them yourself.
- You start AI work in a chat or by choosing a task. For example, AI page
  reading and document translation show how many requests will be sent, to
  which provider and whether you will be charged. They wait for you to press
  Start. If you reopen a document with an unfinished job, the app offers to
  continue. Requests from the terminal or an MCP client can use a subscription
  only after you allow this in **Settings → AI → Advanced**. This permission
  has no hourly cap. An agent can use your subscription to process whole
  documents and page images.
- It asks before the AI fetches a web address that has not appeared in the
  conversation, and you can turn the AI's internet tools off altogether.
  Text hidden in a document or a web page could otherwise steer the AI into
  putting your content into an address it fetches. In an editor's AI window,
  an address the AI wants to read or take a picture from is fetched without
  asking only if it already stands, exactly, in your messages or in what a
  tool returned (search results, a page or file it read). Any other address
  is shown to you first, and nothing is fetched unless you press **Allow**. If you
  turn on **Fetch new addresses without asking** there (off by default), the
  app no longer asks, and that protection is gone.
  Settings → AI Media & Search → **Let AI use internet tools** turns off web
  and image search, image generation and analysis, and fetching by address
  in the editors. Searches are not asked about: a search query goes only to
  the search service.
- It does not look at your screen on its own. **Insert → Screenshot** in the
  spreadsheet and slide editors shows small pictures of your open windows
  and screens only while you have that window open. The one you pick goes
  into your document and nowhere else; the rest is dropped.
- It does not follow addresses inside a 3D model you insert. Only what is in
  the file itself is read.

## Google Drive

Connecting Google Drive is optional and starts only when you press **Connect
Google Drive**. The app asks Google only for the files you choose in Google's
own file picker (`drive.file`), so that it can open them and save your changes
back in place. It cannot see the rest of your Drive. File lists and contents go
directly between this PC and Google; they do not pass through any server of
the project.

Google does not allow Drive data to go to an AI service that uses it to train
its models. Before you can connect, the app therefore asks you to confirm that
model training is off in the AI accounts you use with Drive files, and says
where to turn it off (Claude: Settings → Privacy; ChatGPT and Codex: Settings
→ Data controls → "Improve the model for everyone"; Antigravity: Settings →
Account → "Enable Telemetry", or the same item under `/config` in the
Antigravity CLI). Under Google's terms some third-party models in Antigravity
work only while that item is on. Do not use those models with Drive files.

The desktop app blocks Drive attachments, AI searches and reads in Drive, and
AI requests from tabs opened from Drive when the provider is Gemini, a free
OpenRouter model or GitHub Copilot. The same restrictions apply to Solar Free
while both optional data consents are on. With either consent off, Solar Free
can receive Drive content. See the Solar Free section for what Upstage keeps.

Things the app does with Drive only because you asked: opening a file you
picked, saving a document you opened from Drive, and, while the AI switch is
on, letting the AI in an editor search the files you chose and read them to
answer your request. The AI cannot change, delete, move or share Drive files. Once
content read from Drive is in a chat, the AI stops using web search, image
search, pictures fetched by address and reading a page by address (`read_url`)
in that chat, so that text from a Drive file cannot be carried to those
services.

Cayson Office's use and transfer of information received from Google APIs to
any other app will adhere to the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements. The use of raw or derived user data
received from Google Workspace APIs will adhere to the
[Google Workspace API User Data and Developer Policy](https://developers.google.com/workspace/workspace-api-user-data-developer-policy),
including the Limited Use requirements. The app does not use Drive content to
train AI models, does not sell it, and does not use it for advertising. What
the AI reads from Drive goes to the AI provider you use, under your account
there, as everything else you send to the AI does.

You can remove the app's access at any time with **Disconnect**, or from your
Google Account's security settings.

## WebDAV

Connecting a WebDAV server (Nextcloud, a NAS, a file server) is optional and
starts only when you add one under Settings → Integrations. You type its
address, user name and password yourself, so no server of the project is
involved: folder lists, files and the sign-in go directly between this PC and
that server. The password is kept on this PC only, encrypted by the operating
system; where the system cannot encrypt it, the password is kept until the app
closes and asked for again. Removing a server deletes its saved entry from this
PC and leaves its files on the server untouched. Copies of its files that hold edits
not yet uploaded, or that are still open, stay on this PC (the confirmation says
how many and where) and are never sent anywhere again.

The app does only what you ask: listing a folder you open, downloading a file
you open, and uploading a document you saved. Before replacing a file it checks
that the file on the server is still the one you opened; if it changed, you
choose to overwrite it, save a copy beside it, or keep the change on this PC.
If the server's certificate is one your system does not trust, the app stops
before it sends the password and shows you the certificate's fingerprint. Only
a certificate you then choose to trust is accepted, for that server only, and
its fingerprint is kept on this PC with the server's address.

A WebDAV file you opened reaches the AI
only the way any open document does, through the AI panel you use.

## Your own MCP servers

On first launch, the installed desktop app can register its own local MCP
command with other programs on the PC, even if AI is off. This lets those
programs call Cayson Office tools. Registration itself sends no documents.
See **Automatic connections to other programs** below for the programs
involved and how to disconnect.

You can also add servers under **Settings → Integrations → MCP servers**.
For these connections Cayson Office acts as the client. It calls a server's
tools on behalf of the AI window under the permissions below.

- **What a server receives.** When the AI calls one of its tools, the server
  gets what the AI wrote for that call, which can include content from the
  open document and from attachments; parts hidden from AI stay hidden as
  their labels. The server also gets the key, headers or sign-in token you
  gave for it. What the server does with that is up to whoever runs it, so
  add only servers whose operators you trust. What the server returns goes to
  the AI provider you use, like any other tool result, and is kept in the
  chat history.
- **You decide per tool.** Each tool is **Always allow**, **Ask first** or
  **Don’t use**. At first only tools the server marks as only reading are
  **Always allow**. For an **Ask first** tool the AI window shows what will be
  sent and runs the call only after you allow it. A tool whose description
  changes is held back until you approve the change.
- **Keeping what a server returns inside.** While **Protect what this server
  returns** is on (the default), once that server's result is in a chat, the
  AI in that chat cannot use web tools or other servers' tools, so the
  content cannot be passed on to them. The Agent window cannot enforce this
  and says so when a session starts with such a server.
- **Servers on this PC.** For a server that runs as a program on this PC, the
  app shows the exact command and runs it only after you press **Allow to
  run**. The program runs with your user rights and can read files and reach
  the internet like any program you start yourself. If it needs Node.js, uv
  or Python and this PC has none, the app downloads them only after you press
  **Download**, from the sources listed above, and keeps them in its data
  folder (`mcp-runtimes`).
- **Sign-in.** A sign-in opens the server's own page in your browser; the app
  has no sign-in form of its own. Removing a server deletes its keys and
  sign-in on this PC and asks the server to end the sign-in where it offers
  that. Changing a server's address forgets its sign-in on this PC without
  asking the old server to end it.
- Terminal commands, their MCP server and the app's own MCP server never use
  these servers.

## Project folders

A project is a folder on your PC that you pick under an AI panel's input
(**Add folder** or **New project**). Picking one is up to you; with **No
project** the AI panel works as before.

What is sent with a project request is in the table above. The app reads the
project's files only inside that folder, never a file you listed in its
`ignore` file, never hidden files, and never a document open with unsaved
changes.

Of the shared content, the name, the current value and the short form of each
item go with a request, up to 2,000 characters; old values never do. An item
you switched off stays here. So does an item one of whose values is written in
a document with parts hidden from AI, and all of it stays here while the app
cannot tell what the project's documents hide.

What the app writes into the project folder, and nowhere else in your folders:

- In a `.caysonoffice` folder inside it: `project.json` (the project's name and
  identifier), `instructions.md` (the instructions you write), `memory.md` (the memory), up to three backups of
  the memory from before you pressed **Tidy up**, `ignore` (files the AI should
  not see), and `chats/` (the project's chats: what you typed, the AI's
  answers, the tools used, and which editor and which PC wrote each one), and
  `bundle.json` (the shared content: dates, times, amounts and texts your
  documents have in common, with up to ten old values each; which documents
  are kept in line; and the places you left as they are, as fingerprints).
- New documents the AI makes in a project, changed copies of documents
  included, are saved in that folder, without replacing any file. For each
  document you hand over in the project's tab, a chat is added to `chats/` with
  your message and the AI's short report.
- Documents you align. When you press **Align**, **Take back** or **Undo taking
  back** in the project's tab, the app changes those characters in the
  documents you picked. Finding and changing the places happens on your PC and
  uses no AI.
- Documents you have the AI change. The app always shows you a plan first, and
  only the documents in it are changed, after you press **Start**. Where a
  text was left because you had edited it yourself, it changes when you press
  **Use what AI wrote** or **Delete this text**.
- Nothing else changes a document there: not opening the project, not a change
  of the shared content, not a file that a document was written from.
- The `.caysonoffice` folder is created only when something has to be written,
  not when you merely pick the folder. Moving or copying the folder takes all
  of this with it. Anyone who can open the folder can read it.

**Handing over documents.** In a project's own tab you can ask for several
documents at once: new ones, changes in documents you have, and changed copies
of them. The app works on them in the background, also while you look at
something else, and stops when the app closes. Each document is a run of its
own: the AI provider gets the project's context as in the table above, your
message, what to write or change, the values of this work, your answers to its
questions, and the text of the files it searches or reads. If you asked for a
conclusion, one more request goes out after the last document. Such a run can
read only this project's files. It has no web search, no reading of web pages,
no MCP servers and no Drive search, so what it reads goes to the AI provider and
nowhere else.

- **Documents the AI changes or copies.** Their text goes to the AI provider,
  headers, notes, text boxes and comments included. A document with parts hidden
  from AI or with tracked changes is neither changed nor copied, and the app
  looks again before every run and before it writes.
- **When a file changes that a document was written from.** The app notices this
  on your PC, without AI, and shows it in the document's row. Only when you
  press **Bring up to date** and then **Start** does the AI provider get the
  lines that are different.
- **Another AI for writing.** In the project's settings you can pick one AI for
  the chat and another for writing the documents. If they belong to two
  companies, **both get content of your documents**. The app says so when you
  pick them.
- **A draft of the instructions.** When you press **Make a draft**, the first
  8,000 characters of each document you ticked (up to ten) go to the AI used for
  the chat, once. Nothing is written into the instructions until you add it.

Things to know:

- **What you type can end up in the memory.** The AI writes facts, choices
  and decisions from the chat into `memory.md` on its own, without asking.
  Each time it does, the AI panel shows what it wrote with a **Remove**
  button, and you can see and edit the whole memory in the settings of the
  project's tab or in any text editor. Parts hidden from AI never reach the AI, so it
  can only write their labels; text you typed into the chat yourself can be
  written down. You can turn memory off per project.
- **Synced folders upload it.** If the project folder is inside OneDrive,
  Google Drive for desktop or a similar synced folder, that service uploads
  the instructions, memory, shared content and chats along with your other files. The app
  says so once, the first time you pick such a folder. Files that are only
  online are not downloaded by the app on its own: when the AI wants to read
  one, the app asks you first, and the download is done by that service.
- **A folder from someone else is checked once.** When you add a folder that
  already holds instructions, memory, shared content, `AGENTS.md` or
  `CLAUDE.md` this installation did not write, or chats written on another PC, the app shows
  them and asks whether to use them. With **Use without instructions**, none
  of them is sent and chats from other PCs are not listed. After that it does
  not ask again; when instructions, memory or shared content change outside the
  app, the AI panel says so once.
- **A folder the app cannot write to** (read-only, removed drive, no
  permission) is still read, but its chats and memory are not saved, and the
  app does not save them anywhere else instead. The AI panel says so.
- **Agent mode** can change files in its project folder, the `.caysonoffice`
  folder included.

What stays on this PC only, in `app-settings.json` in the data folder: the
list of your projects (paths, pinned, last used), your answer to the check
above with fingerprints of the instructions, memory and shared content the app
last saw, which project each document uses, how you hand over documents in each
project (the AIs you picked included), and the random installation value.

Also on this PC only, in the data folder, and never uploaded by the app:

- **Copies of documents the app changed** (`project-copies`). Before the app
  changes a document, for an alignment or because you had the AI change it, and
  before it takes a change back, it keeps the whole file as it was, with a
  record of what was changed (the text around each place included, and what the
  AI wrote where your own text was left). That is your document content, as
  plain files. **Done checking** deletes the copies of that document; otherwise
  the app deletes them when it starts, once they are 30 days old. If you put a
  password on the document afterwards, the app deletes its copies when it
  notices. Removing a project from the list, or moving a document to another
  project, does not delete them earlier. For changes made by the AI, a note that
  they were put in stays for the 30 days, with numbers and fingerprints only.
- **What the app counted** (`project-bundle-state.json`): numbers, versions and
  fingerprints of the documents, whether a document hides something from AI,
  values one document writes differently, and the last 200 proposals per project an AI
  made. It holds no other text of your documents.
- **Documents you handed over** (`project-work`): your message, what each document
  should say, the text or the changes written so far, the AI's questions and your
  answers, and which files were read, as plain files. For a document that is
  changed or copied, also the whole file as it was when the work on it began.
  That file, the text and the answers are deleted once the document is done; the
  rest once you have opened or checked every document. A document that has been
  stopped for 60 days is dropped when the app starts, and removing the project
  from the list deletes all of it. While a file is made or a workbook changed, a
  copy is in a temporary folder (`caysonoffice-work-…`); if the app ends before
  that is over, the folder is deleted when the app starts again.
- **What documents were written from** (`project-work`, in a folder `sources` for
  each project): for each document the AI made or changed for you, the text of
  the files it read for it, up to the first 200,000 characters of each, compressed
  but not encrypted, and fingerprints. Parts hidden from AI are not in it; a part
  you hide later stays in the text that was kept before. The app compares this
  with the files to tell you that one has changed. It is replaced when the AI
  changes the document again, and deleted when the document is deleted or is no
  longer one you make in the project, when you take a document that is not done
  off the work, or when you remove the project from the list.
- **What came from Google Drive** (`project-drive-marks.json`): which project chats
  and which documents the app made or changed hold content of Drive files, so
  that the Drive restrictions still apply later. Only identifiers and file paths.

## Whether your content is used for AI training

Check the terms and data controls for the AI provider and plan you use.
On desktop, subscriptions can send content to Anthropic, OpenAI, Google or
GitHub. The table above describes the choices for each connection, including
free services. API-key providers have their own policies.

## What desktop AI programs keep on your PC

- **Agent mode** gives Claude Code and Codex a copy of the skills turned on in
  Settings → Skills and of the project folder's skills, kept in
  `%LOCALAPPDATA%\CaysonOffice\agent-skills`, and a temporary folder per session that
  is deleted when the session ends. The program can create and change files in
  the project folder you chose; those are your files and stay there.

- **Claude Code** is started without session persistence, so it does not save
  the conversation to its session files.
- **Codex** is started with conversation-history saving switched off and with
  throw-away (ephemeral) threads. Codex still keeps a diagnostic log database
  of its own on your PC; the project could not inspect what it contains.
- **Pictures made through Codex.** Codex keeps its own copy of every picture
  it makes, in `~/.codex/generated_images` (roughly 0.4 to 1 MB each). That is
  Codex's own behaviour. Cayson Office takes the picture from Codex's answer and
  never reads, changes or deletes anything in that folder, because `~/.codex`
  holds your Codex login. Delete the copies yourself if you do not want them.

- **Pictures made through Antigravity.** Antigravity is used when you chose it
  for images, or when Codex cannot make them. Each picture is made in a
  temporary folder that Cayson Office creates for that one picture and deletes
  when it is done, the program's record of the request included.

## What stays on your PC

These records are stored locally. If you share a file, sync its folder or use
a network feature, the content described above can also leave your PC.

- **Your documents**, wherever you save them, together with the helper files
  some editors keep next to a document.
- **What you record in a slide deck** (Slide Show > Record, Insert > Audio >
  Record Audio): the microphone is open only while you record, with "Recording"
  and the time on screen. The sound goes **into the deck** when you choose to
  keep it, so whoever you give the deck to gets the sound with it. A recording
  you do not keep is not stored anywhere.
- **Your Hangul References library** (`hwp-bibliography.json` in the data
  folder): bibliographic entries, tags, memos and verification flags you added,
  imported or saved as candidates. It is stored locally on your PC with no cloud
  sync, sends nothing on its own when you work without AI, and is exported only
  to a file path you choose yourself; entries are sent to your chosen AI
  provider only when you invoke AI bibliography tools in the AI panel (see
  **What leaves your PC** above).
- **Your Hangul macros** (`hwp-macros.json` in the data folder): the key and
  script macros you recorded, wrote, imported or drafted, together with their
  names, descriptions and shortcut slot assignments. They are stored locally on
  your PC with no cloud sync. Recording or running macros and importing or
  exporting plain-text `.ieummacro` files stay completely offline on your PC,
  and the app never runs macros embedded in documents.
- **AI chat history**, kept in the app's data folder
  (`%APPDATA%\CaysonOffice`). Chats in a project are kept in that project folder
  instead (see **Project folders**); a synced project folder is uploaded by
  its sync service.
- **Your Google Drive sign-in**, if you connected Drive (`google-drive.json`
  in the data folder), encrypted with the system's protection for your user
  account (Windows' own protection, the macOS keychain, or on Linux a desktop
  keyring such as GNOME Keyring or KWallet). It is deleted when you
  disconnect. If this PC cannot encrypt it (on Linux, also when no keyring
  holds the key), it is not saved and the connection lasts until the app
  closes.
- **The MCP servers you added** (`mcp-servers.json` in the data folder): each
  server's name, address or command, the tools it offers with what you
  allowed for each, and its guidance text. Keys, header values, sign-in
  tokens and environment variable values are encrypted with the system's
  protection for your user account (on Windows, macOS, and Linux with a
  desktop keyring); where that is not possible they are not saved and last
  until the app closes. A key written into a server's address itself is
  stored as part of that address, unencrypted. The last lines a server on
  this PC printed as errors are kept in memory only, never in a file.
- **Programs downloaded for servers on this PC** (`mcp-runtimes` in the data
  folder): Node.js, uv and the Python uv installs, used only by those
  servers. Your PC's own settings and `PATH` are not changed.
- **Drive files you attached to an AI chat**, in a temporary folder
  (`ieumoffice-drive-attach`), deleted after a week.
- **Copies of the Drive files you opened** (`drive-cache` in the data
  folder), with a list linking each copy to its Drive file. They are your
  document content, as plain files. A copy you have not opened for a month
  and that holds no change still to be uploaded is deleted when the app
  starts.
- **Your ChatGPT connection**, if you connected ChatGPT in the app
  (`chatgpt-connection.json` in the data folder): the sign-in OpenAI gave this
  app, encrypted the same way as the API keys below, plus an ID for this
  installation and for your account at OpenAI. No e-mail address is stored.
  Disconnecting asks OpenAI to end the sign-in and deletes it here. You can
  also see and limit what the app uses, or disconnect it, in ChatGPT's
  settings (Usage).
- **Settings, including any API keys you entered**
  (`ai-settings.json` in the same folder). On Windows the keys are encrypted
  with your Windows account (DPAPI), and on Linux with your desktop keyring
  (GNOME Keyring or KWallet), so a copy of the file on another PC or another
  account does not show them; programs running under your own account can
  still open them. On macOS, and on Linux without a keyring, they are stored
  as plain text, so anyone who can read your user profile can read them. The read-only GitHub
  token used to read private GitHub files is stored the same way and is sent
  only to `api.github.com`.
- **The record that you accepted a login billed by usage**, kept in the same
  folder. It is cleared when the kind of login changes or you sign out.
- **The automatic-call ledger**: the times of subscription requests made by
  terminal commands and MCP clients during the last hour, shown as a count by
  the `capabilities` command. It holds no content.
- **The PDF result store** (`pdf-store` in the data folder): the text the AI
  read from PDF pages, translations together with the provider and model that
  made them (and your own edits of translated paragraphs), passage cards (the
  passage you selected, where it is, and the AI's explanation or translation),
  AI highlight suggestions with their categories and whether you accepted or
  dismissed them, document overviews, and the progress of unfinished jobs, so
  that a stopped job can continue, the editor can show them again and
  conversions can use them. This is document content, kept as plain,
  unencrypted files until you delete it; terminal commands use the same
  folder. Translations of EPUB books (the translated text of their chapters,
  title and contents labels, with the provider and model) are kept in the same
  folder, keyed by a fingerprint of the book file. Delete it all under
  Settings → General → **Saved AI results** → **Delete all**, or one
  document's share with **Delete this document's stored AI results** in the
  PDF editor.
- **The links between PDFs and their notes** (`note-links.json` in the
  `pdf-store` folder): for each PDF you linked to a Markdown note, the PDF's
  file path, the note's file path, a fingerprint of the PDF's content and a
  time. It is keyed by the PDF's path so that the note is found again after
  you save the PDF. **Delete all** above removes it as well; deleting one
  document's stored AI results does not. The notes themselves are ordinary
  files where you saved them and are never deleted by the app.
- **View settings of the PDF editor's reading tools** (whether passage marks,
  the highlight preview and the overview section are shown, and the width and
  text size of the translation column), kept by the editor. They hold no
  document content.
- **Signatures you choose to keep** in Word, Excel, HWP or PDF.
  Keeping a new signature is off each time you open the dialog. If you turn
  it on and place the signature, the app keeps it in a shared list on this
  PC. The list holds up to ten signatures in an unencrypted file called
  `pdf-signatures.json` in the app's data folder. You can remove a signature
  in the dialog. In **Settings → General → My signatures → Manage**, you can
  confirm removal of one or all displayed signatures. They stay until removed
  or displaced by newer entries. Turning off or clearing Recent has no effect
  on this list. Removing a signature leaves signatures already in documents intact.
- **Your reading positions on this PC** are kept locally by file path.
  Word, HWP, slides and Markdown remember scroll or slide progress. Source
  files remember scroll offsets, the caret and a change detector. PDF remembers
  page, offset and chosen zoom. Sheets remembers the sheet, cell and scroll
  origin with a file fingerprint. Each editor keeps up to 100 entries per
  browser storage key. EPUB keeps up to 1,000 chapter and block positions with
  its shared viewing preferences in `epub-reading.json`.
  In **Settings → General**, turning off **Remember reading positions** stops
  restoring and recording them. Existing positions remain until replaced or
  removed with **Clear reading positions**. This preserves documents,
  recovery copies, signatures and EPUB viewing preferences.
  Hiding, disabling or clearing Recent leaves editor positions alone.
  Home shows **Continue reading**, progress and available thumbnails only
  while both Recent options and reading positions are on. The app requests
  thumbnails locally for visible entries and keeps no separate thumbnail archive.
  Up to 100 progress summaries (path, file size, modification time and
  position) are kept in `reading-progress.json` when the app remembers
  reading positions and records Recent files.
  Clearing either history removes those summaries.
- **Automatic connections to other programs** are separate from the AI
  switch in setup. At launch the installed app looks for Claude Code, Codex
  and Antigravity. Once for each one found, it registers the local
  `caysonoffice` MCP command in that program’s configuration. For Claude Code and Codex
  it can also install or update the bundled skill. A program installed later
  can be connected on a later launch. **Settings → Integrations** shows the
  connections and lets you disconnect. Disconnecting removes the MCP entry
  and leaves installed skills in place. The app remembers handled programs
  in `app-settings.json` under `autoConnectedPrograms` so it will not reconnect
  a disconnected program automatically.
- **Recovery copies of unsaved work.** The Word, Excel, PowerPoint, PDF,
  Markdown, HTML, mind map, HWP, diagram, whiteboard and image editors keep
  the latest recovery copy of each changed document. Each editor has its own
  folder in the app's data folder (`docs-autosave`, `sheets-autosave`,
  `slides-autosave`, `pdf-autosave`, `markdown-autosave`, `html-autosave`,
  `mindmap-autosave`, `hwp-autosave`, `diagram-autosave`, `whiteboard-autosave`,
  `image-autosave`). A recovery copy contains your document content. The
  image editor uses PNG. Copies are unencrypted except for the protected
  files described below. A small note beside each copy holds the document's file path, its
  tab title and when the copy was made. Documents you have never saved get
  their copies there as well; the app does not create files in your own
  folders for them. Your original file is not changed until you save. A copy
  is deleted when you save the document, close it with **Don't Save**, choose
  **Discard** when the app offers it back, or close the document with no
  unsaved changes, and any copy left untouched for 30 days is deleted when
  the app starts. Recovery copies of password-protected Word and PowerPoint
  documents use the same password. If the app cannot protect a recovery copy,
  it skips it. Password-protected Excel, HWP and PDF files have no recovery
  copies. Excel can use unencrypted working files in the operating system's
  temporary folder (`genoffice-imports` and `genoffice-sheets-sessions`).
  The app cleans them up on close and checks for files left by a stopped
  process at startup. The PDF editor
  works on a file, so when it brings back a PDF that was never saved it also
  places the restored copy as a working file in the operating system's
  temporary folder (`genoffice-pdf-recovery`). That file is your document
  content as well, kept as a plain file; it is removed when the tab closes or
  the document is saved, and leftovers older than a day are removed when the
  app starts.
- **Voice notes**. What you record is
  written straight to `voice/sessions` in the data folder by a small program
  that comes with the app, and goes into the `.voicenote` file when you save.
  Writing down who said what happens on this PC. A computer that is plugged in
  and has memory to spare begins while you are still recording; what it has
  written by then lies in the same folder and goes with the recording when you
  discard it. The sound and the text in the
  note file and in that folder are kept as they are, not encrypted. The folder's
  sound is deleted once the app has checked that the saved file holds it, and
  the rest once the text is in the file. A recording you have not saved stays
  until you delete it; it is not deleted after 30 days. The microphone is open
  only while you record and while the start screen shows how loud it is. So
  that nothing is lost, recording goes on when the window is hidden and when
  the app crashes; it ends by itself when the app has not come back after ten
  minutes. Nothing by which a voice could be recognised is stored: the numbers
  of the speakers mean something only within one note. Another AI program you
  connected through the app's own MCP server can read the text of a note that
  is open, never its sound. The sound, the text, the length and the number of
  speakers are never written to a log.
- **The speech models** (`speech` in the data folder, or `video/speech` from an
  earlier trial), once you downloaded them for voice notes or for the captions
  of a video (the video editor is on trial, not in released versions). They hold nothing of
  yours. You can delete them under Settings → General.
- **The session record** (`session-record.json` in the data folder): the
  kind, file path and title of each open document tab, their order, which tab
  was in front, the split view, and whether the app was closed normally or
  restarted to install an update, so that the tabs can come back after the app
  or the PC shuts off unexpectedly, and after an update.
  It holds no document content and is never sent anywhere.
- **What the diagram editor's draw.io keeps for itself**: the scratchpad,
  the shape libraries you add, recent colors and similar settings, in the
  browser storage of the diagram tab's own profile (`Partitions/ieum-diagram`
  in the data folder). Shapes you put in the scratchpad or a library are your
  content, kept as plain data. They are never uploaded.
- **The desktop search index** stores paths and metadata for supported files in folders you add to Home. The app also reads and indexes eligible text in the background so a search can match file contents. It applies supported hiding marks before indexing. Images, CAD drawings and files that cannot be read safely are indexed by name only. The index stays in the local data folder.
- **Recent files and diagnostic logs** stay in the data folder. In
  **Settings → General**, you can hide Recent on Home or stop recording new
  entries. Either choice hides the list on Home but keeps the existing
  history. Clearing Recent removes that history, including the app's recent
  documents list in Windows and macOS.
- **Records of which documents were made from which files**
  (`document-links.json` in the data folder), written when a document made
  with "Make a new document" is first saved, and only if its tab actually
  made something: an AI run started there with at least one of the handed-over
  files attached, or a conversion without AI was done there. They hold the
  file paths, the
  time and whether AI was used, not your request. Nothing is written into
  the documents themselves, and the records do not travel with a file to
  another PC.
- **The crash record** (`crash-log.jsonl` in the data folder): one line each
  time an editor's page process, the graphics process or another helper
  process ends abnormally, or the app meets an unexpected error, one line
  when the PC or the app's main process runs short of memory (at most every
  10 minutes), and one line at the next start when the app's main process
  ended without closing normally. A line holds the time, what ended, the reason word
  Chromium reports (such as `crashed` or `oom`), the exit code, which editor it
  was (such as `docs`), and memory figures in whole megabytes: the app's own
  memory use, the main process's own memory and its JavaScript heap against
  that heap's limit, the PC's free and total memory, how many AI requests and
  AI programs were running, and, for a main process that ended, how many
  minutes it had been running and how long ago it last wrote its figures. To
  make that last line possible, the running app writes the same memory figures
  and two times to `crash-heartbeat.json` in the data folder every 30 seconds
  and marks the file when it closes. When an agent session cannot start, one line holds
  the time, the program (`codex` or `claude-code`), a short code for the
  failure (such as `refused thread.start -32600`) and the error's type (such
  as `Error:EACCES`); the agent window shows the same code. When the app stops
  an AI run by its own rule (what the AI sent to edit the document could not
  be used several times in a row, its edits kept failing, or it repeated the
  same step), one line holds the time, the editor, which rule it was, how
  often each kind of fault occurred (such as `truncated:2`), the name of one
  of the app's own tools (such as `insert_table`), how many edits had run and
  whether the document had been changed. It holds no
  document text, file names, paths or error messages, and it is kept under
  64 KB by dropping the oldest lines. The app never sends it anywhere; if you
  report a problem, you can attach it yourself. No crash dumps are written.
- **The spreadsheet save-failure record** (`sheets-save-failures.jsonl` in
  the data folder): one line each time a spreadsheet save could not be opened
  back and your file was therefore left as it was. A line holds the time, the
  app version, what kind of file the tab was opened from (such as `xlsx` or
  `csv`), the size of the result that failed, and the reason in a few words
  (such as which part of the workbook the engine could not read), with any
  file path replaced by `<path>`. It holds no cell contents, and it is kept
  under 64 KB by dropping its older half. The app never sends it anywhere; if
  you report a save problem, you can attach it yourself. The same short reason
  is shown at the end of the save error message.
- **The update record** (`update-log.txt` in the data folder): what the
  installed app's updater did, one line each time — the checks, downloads and
  the installer it started (silently or in the installer's own window). A line
  holds the time, version numbers, the release download addresses and the
  paths of the downloaded installer and of the app, which include your Windows
  user name. It holds no document content. It is kept under 256 KB by dropping
  its older half, and the app never sends it anywhere. Next to it,
  `update-install-attempt.json` remembers the last installer start (the
  version it was for, the version that started it, how, and how many tries in
  a row it was) so the next launch can tell you when an update did not install.
- **Your skills** (`~/.caysonoffice/skills`): the skills you added or made.
  A template you save with a skill is a copy of your document, kept in the
  skill's folder (`assets/`); it holds whatever that document held, so use
  **Make a blank template** to clear names and other filled-in values first.
  A skill exported as a zip carries its template documents with it. Removing
  a skill moves it to the system trash. Which skills are on is kept in
  `app-settings.json` in the data folder.
- **Earlier versions of your skills** (`~/.caysonoffice/skill-history`): when
  you edit one of your skills, install another over it or update it, the
  version before is kept here as a zip (template documents included) so you
  can go back to it. They stay until you delete them in Settings ▸ Skills;
  removing a skill moves its earlier versions to the system trash with it.
- **The command-line audit log** (`~/.caysonoffice/cli-audit.jsonl`): one line
  per `caysonoffice` command with the time, the arguments, the result and the
  output path. Set `GENOFFICE_AUDIT_LOG=off` to disable it.

Uninstalling the app does not necessarily delete these folders; remove them
yourself if you want them gone.

## Cayson Office Mobile (Android and iOS)

Cayson Office Mobile opens files locally on your phone or tablet. The app
has no ads or Cayson Office analytics. In-app feedback and AI answer reports
are disabled. Built-in PDF tools run on your device. These include merging,
splitting, extracting and rotating pages, reversing page order, removing blank
pages or annotations, converting images to PDF, exporting text, compressing,
encrypting, decrypting and repairing PDFs.

In **Settings → About this app**, you can open **Privacy policy**, **Check
for a new version** or change **New version notice**. Version history and
licenses are available offline. For a guide to permissions, open
**Settings → How to use → Permissions and access**.

In Document Scan, **Document** uses the system scanner. **Book** uses the
app's own camera screen and processes pages locally, including splitting
spreads, flattening curved pages, removing fingers and cleaning up images.
Scanning does not upload your images, processed pages or recognized text.
On **Android**, the app asks for camera permission only when you use [Book].
[Document] scanning and on-device text recognition (including for [Book]
pages) use Google ML Kit, which is not initialized when you open the app
and is initialized only the first time you start [Document] scanning or
on-device text recognition. It runs scanning and text recognition on your
device, but once initialized it sends SDK diagnostic and usage metrics directly
to Google (see the table below). On **iOS**, Document Scan uses Apple's built-in
VisionKit, AVFoundation, and Vision frameworks and sends nothing.
In a PDF, **turning handwriting into text and finding handwriting** also happen
on your device: no stroke and no text you wrote is sent. On **Android** this uses
Google ML Kit too. The app first tells you so and asks before it downloads the
recognition model for your language from Google; from that first use on, ML Kit
sends the same metrics and the language it was set to. On **iOS**, Apple's Vision
reads the handwriting and nothing is downloaded. What was read is kept in memory
only, until the app closes.

- **Camera access.** On **Android**, [Document] scanning uses Google's
  document scanner on its own screen and does not request camera permission.
  The app asks for camera permission only the first time you use **[Book]**,
  which opens the app's own camera screen. On **iOS**, iOS asks for camera
  permission the first time you scan. You can choose to share the resulting
  document separately.

- **File access.** The app can access files and folders you select through
  the system picker (Android Storage Access Framework or iOS Files), folders
  you link in the Folders tab (kept as an OS folder grant or security-scoped
  bookmark), and files you share into the app.

  On **Android 11 or later**, the app creates `Documents/CaysonOffice` in
  shared storage at startup and offers it as the default for new files.
  It uses Android's media index to save and list its own files there without
  extra permission. You can also find them in your device's Files app.
  Uninstalling the app leaves these files in place. After reinstalling,
  use **Open file** to select them again or turn on **All files access**.

  On **Android 11 or later** you may also turn on the
  optional **All files access** permission during setup, in **Settings →
  How to use → Permissions and access** or in the Folders tab. This lets
  the app query the media index across the device for file names, locations,
  sizes, modification dates and identifiers needed to open files. **Documents on this device** starts
  with documents and drawings. Image listings are requested when you select
  **Images**. Building the list does not read file contents or image pixels.
  Hidden, private, trashed, pending or unindexed items may be missing. You can
  still use the system picker or link a folder. The list stays on your device.
  Sharing and uploading to Drive are separate actions you choose.

  Opening a file or explicitly searching its contents reads it locally.
  A content search can cache extracted text for 39 supported extensions.
  Files protected by passwords or distribution restrictions are excluded.
  DOC, DOT, PPT, PPS, POT, ODS, images, CAD drawings and voice notes can be
  found by name only. You can clear the local cache in
  **Settings → Storage and backups**. Turn the permission off in Android
  Settings to return to picked and shared files, linked folders and the app's own files.
  Without that permission, and always on iOS, the app does not scan the rest of
  your device storage.

- **Microphone and notifications.** For voice notes and recordings in PDFs,
  the app asks for microphone access. It checks the sound level on the start
  screen without saving that sound. Recording begins when you start it and
  can continue with the screen off or another app open. On Android, the app
  asks to show notifications for recording and transcription progress. On
  iOS, the system shows its microphone indicator. Transcription is local.
  A recording you make while writing in a PDF is put **into that PDF**, as an
  attached file, with the time at which each stroke was written. Whoever you
  send the PDF to gets the sound with it. You can delete the recording in the
  app; once you save, its sound is gone from the file.
- **Reading a PDF aloud.** The app hands the text to the voice (text-to-speech)
  app chosen on your phone: the one set in Android's settings, or the system's
  own voices on iOS. It uses only voices that are installed and that say they
  need no network; when there is none for the language, it does not read. How a
  voice app from another company treats the text is up to that app.
- **Google Drive (optional).** In builds that include it, connect under
  **Settings → Google Drive**. Drive is available on iPhone and iPad. The
  current Android build omits it. The Android details below apply to builds
  with Drive enabled.
  The app may reach only the files you choose in Google's own window and the files
  it makes, not the rest of your Drive. On **Android**, Google Play services holds
  the sign-in and the app keeps a one-hour access token in memory only. On **iOS**,
  you sign in on Google's page in a system window, and the sign-in token is sealed
  with a key from the device's key store. A file you open is copied into the app's
  own storage and saved back to Drive when you save; you can clear these copies
  there. **Disconnect** removes the connection from this device only: to take back
  all access, remove the app under third-party connections in your Google Account.
- **AI is off by default.** Turn on **Settings → Enable AI Assistant** to
  see what is sent and to whom. After you agree, manage providers under
  **Settings → AI Connections**. While AI is off the app hides AI controls
  and makes no AI or web search requests.
- **Solar Free on mobile.** What the **Solar Free** section above says about the
  notice, the two optional consents, withdrawing them, and what Upstage sees and
  stores holds on the phone too, with these differences. The phone app has its
  own address at Upstage's service and its own install token, sealed with a key
  from the device's key store; the token is never shown to the app's screens.
  Any proof of work runs on your device. While both optional data consents
  are on, Solar Free cannot receive files opened from Google Drive. Files
  shared by another app are treated like other local documents. The app sends
  nothing to Solar Free before you start it or while AI is off.
  The same age limit (14 or over) is shown on the start sheet.
- **Subscriptions.** Mobile does not run desktop subscription programs.
  Direct ChatGPT sign-in is disabled on mobile. You can still connect
  ChatGPT directly on desktop.
- **Password-protected files.** Word and PowerPoint documents opened with a password
  do not read or save chat history, even after Save As. Password-protected Excel
  workbooks can only be saved or shared with their password protection intact.

### What leaves your mobile device

OpenCode chat requests include a random session ID to group turns in the same run.

| When                                                                                                                                 | What is sent                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Where it goes                                                                                                                                                                                                                |
| ------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| You save an API key under **Settings → AI Connections**                                                                              | Your key, to check access or list available models. No document content is sent.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | The selected provider's official HTTPS endpoint. OpenCode Go and OpenCode Zen use `opencode.ai`.                                                                                                                             |
| You turn AI on and send a request from an editor                                                                                     | Your message, conversation, any attached image the model can read, and the document content needed for the request. AI hiding marks in Markdown and HTML are respected. See the details below for Word, PowerPoint, EPUB and mind maps. With OpenRouter free, requests use only `:free` models and paid plugins are refused                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | The provider or HTTPS server you chose under **Settings → AI Connections**. Providers of free services, including free OpenRouter models and Gemini's free tier, may use what you send to improve their AI under their terms |
| You use AI beside a voice note                                                                                                       | Besides the message and any text you selected: the length of the note, the speaker names you see, how much text and how many marks and memos there are, and, when the AI reads the note, its text, the times, your marks and memos, and where the recording was interrupted. Never the sound, and nothing about how a voice sounds                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Wherever the AI you chose runs (the rows above and below)                                                                                                                                                                    |
| You turn on Solar Free and use it (**Settings → AI Connections** or **Start with Solar Free** in the AI sheet)                       | Your conversation and document text, the app install token and your IP address. Solar Free receives no images                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | **Upstage** keeps conversations for one year only if you opt in to both optional consents. It keeps connection information, the token and service usage records for one year. See **Solar Free** above                       |
| You connect Google Drive (**Settings → Google Drive**), or tap **Choose from Google Drive**                                          | Google's sign-in, consent, and file window open. The app gets a sign-in token, the ids of the files you choose, and the name and email of the account, to show them                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | **Google**: Google Play services on Android; `accounts.google.com` and `oauth2.googleapis.com` on iOS; Drive at `www.googleapis.com`                                                                                         |
| You look at, search, open, or save the Drive files you chose                                                                         | Your search words among those files; a file you open is downloaded. When you save, the saved file goes back to Drive: in place of that file, or as a new file (a copy you chose, or the Office file made for a Google document). A save made without internet is sent later                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | **Google** Drive (`www.googleapis.com`), under your account                                                                                                                                                                  |
| The AI searches or reads the Drive files you chose (**Let the AI find and read files in Drive**, on once you connect)                | Google receives the AI's search words and requests for files it reads. The AI provider receives the list of matches and the text it reads. Files with parts hidden from AI are skipped. The app blocks Drive content, including an open Drive document, for Gemini and free OpenRouter models. It also blocks Solar Free while both optional data consents are on                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | **Google** and the AI provider you chose                                                                                                                                                                                     |
| While AI and **Let AI use internet tools** are on, the AI searches the web or images                                                 | The search query only (no keys and no cookies)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | **Parallel** (`search.parallel.ai`) and **DuckDuckGo** (`html.duckduckgo.com`, `duckduckgo.com`)                                                                                                                             |
| While AI and **Let AI use internet tools** are on, the AI reads a web page by address or fetches a picture                           | A GET request for that public address (no cookies; private and loopback addresses are blocked). Addresses that have not appeared in your messages or tool results require your confirmation before anything is fetched, unless you turn on **Fetch new addresses without asking**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | The website named in the address; returned page text then goes to the AI provider in use, as for chat                                                                                                                        |
| You open an HTML document that references external web resources                                                                     | Requests made by the HTML document's own markup when rendered in the system WebView                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | The servers referenced by that HTML file                                                                                                                                                                                     |
| You tap **Privacy policy** under **Settings → About this app**                                                                       | Nothing is sent by the app itself. It opens this page in your system browser                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | **GitHub** (`github.com/Cayson-Choi/cayson-office-releases`), in your browser                                                                                                                                                |
| Home opens with **New version notice** on (once per launch), or you tap **Check for a new version** in **Settings → About this app** | Android requests release information from GitHub. If you tap **Update**, the app downloads the APK or reuses a verified copy. On iOS the lookup includes the app ID (`com.ieumoffice.mobile`) and device region. **Update** opens the App Store. Neither check includes a personal or device identifier                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | **GitHub** (`Cayson-Choi/cayson-office-releases` and GitHub download servers) on Android. **Apple** (`itunes.apple.com`) on iOS                                                                                              |
| You tap **Print** or **Export as PDF** in a mobile editor                                                                            | A PDF made on your device. It includes the current sheet in spreadsheets, the current chapter in EPUB or one A4 page with the edited image in the image editor. **Print** sends it to the system print service. After export, **Share** opens the system share sheet and **Save** writes a new file at the location you choose. Password-protected and distribution documents are refused                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | The printer, app or file location you choose                                                                                                                                                                                 |
| You use **Document Scan** (or on-device text recognition) on **Android**                                                             | Scanning and text recognition do not upload your images, processed pages, PDFs or recognized text. [Book] uses the app's own camera screen (asking for camera permission only when you use [Book]) and processes pages locally, while [Document] scanning and on-device text recognition (including [Book] pages) use **Google ML Kit**. Google ML Kit is not initialized when you open the app; it is initialized only the first time you start [Document] scanning or on-device text recognition. Once used, the **Google ML Kit** Android SDKs (`play-services-mlkit-document-scanner` and `play-services-mlkit-text-recognition-korean`) automatically send diagnostic and usage metrics: device information (manufacturer, model, OS version/build, ML hardware accelerators), app package name and version, a per-installation identifier used for thin-feature diagnostics, API configuration (such as image format and resolution), feature version, event types, input/output sizes, performance metrics, and error codes; and may contact Google Play services to download or update on-device models. ML Kit provides no switch to turn off these metrics | **Google** (Google ML Kit / Google Play services), encrypted in transit over HTTPS. Governed by Google's ML Kit Terms & Privacy (`developers.google.com/ml-kit/terms`). Not used on iOS                                      |
| You turn handwriting in a PDF into text, or look for it, on **Android**                                                              | Your strokes and the text read from them stay on your device. After you agree in the app, **Google ML Kit** (`digital-ink-recognition`) downloads the recognition model for the app's language once (about 20 MB, over Wi-Fi only unless you turn that off), so Google learns which language it is. From then on ML Kit sends the metrics of the row above and the configured language. ML Kit provides no switch to turn off these metrics                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | **Google** (Google ML Kit and its download servers), encrypted in transit over HTTPS. Governed by Google's ML Kit Terms & Privacy (`developers.google.com/ml-kit/terms`). Not used on iOS                                    |
| You use **Read aloud** in a PDF                                                                                                      | The text being read, a few sentences at a time. The app itself sends nothing over the network, and uses only installed voices that say they need no network                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | The voice (text-to-speech) app chosen on your phone                                                                                                                                                                          |
| You share or send a PDF that has a recording in it                                                                                   | Nothing is sent by the app itself. The PDF goes as it is, with the recorded sound and the times of the strokes in it                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | The app or person you pick in the share sheet                                                                                                                                                                                |
| You press **Share** in a voice note                                                                                                  | Nothing is sent by the app itself. It makes the document you chose, or a copy of the note, and hands it to the system share sheet. The app's own sheet shows whether the sound and your marks and memos go along, and you can change it there. At first only the text is chosen. The sound is chosen from the start in two cases: a note that has no text yet, and **Send to computer**, which also takes the marks and memos. **Share** on a note in the home's list hands over the note file as it is, with the sound, marks and memos in it; the app says so and asks first                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | The app or person you pick in the share sheet                                                                                                                                                                                |
| You agree to download speech models for a voice note                                                                                 | Requests for the models (about 638 MB in total), over Wi-Fi unless you change that setting. The app checks the downloads against their expected SHA-256 values. Transcription sends no audio or text                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | **Hugging Face** (`huggingface.co/handy-computer` and its download servers). Retries use the same source.                                                                                                                    |

Network services see the public IP address your device connects from.

**Android updates.** The app checks the APK size and SHA-256 against the
release information before opening Android's installer. Android may first
ask you to allow installs from this source. You decide whether to install.

**Sharing files.** Sharing from Home sends the original file. Sharing from
inside a document can send a converted copy or an edited copy that includes
unsaved changes. The app hands the file to the app you choose.

**What a mobile AI can read.** In the following editors the AI can answer
questions but cannot edit the document.

- **Word** sends body and table text, including unsaved edits. It omits
  tracked deletions, comments and images. Before 1.3.1, mobile Word also
  sent text you had hidden from AI on your PC. It now sends only the label
  (`{{label}}`) in place of that text, including in part titles and tool
  results. If the app cannot tell what to hide, it sends no request.
  For files with hiding marks, it leaves out your selection and does not
  load or overwrite earlier conversations, which may quote hidden text.
  A pasted copy of hidden text and a hidden cross-reference keep their mark
  when you save. If the app finds a mark missing after saving, it blocks AI
  until you reopen the file. After Microsoft Word has saved the file, the label reads
  `{{private}}`; see [How far hiding reaches](#how-far-hiding-reaches).
- **PowerPoint** sends slide text and speaker notes without images. Parts
  hidden on the PC are sent as `{{label}}`. The app sends nothing if a mark
  cannot be resolved or you edited notes with hidden parts in this session.
- **EPUB** sends the current chapter and other chapters the AI asks to read.
- **Mind maps** send the current sheet's outline, topics, notes and labels
  and any other sheets the AI asks to read.

### What stays on your mobile device

- **History and reading positions.** The app's private data folder holds
  settings (`prefs.json`), recent files (`recent.json`), linked folder grants
  (`folders.json`), favorites and groups (`favorites.json`) and reading
  positions (`readers.json`). The app can remember your place in HWP (page
  and flow views), Word, PDF, Markdown, text and EPUB, your worksheet in
  Excel and your slide in PowerPoint. Dismissing **Continue reading** is
  temporary. Turning history off stops recording recent files and positions.
  In **Settings → Storage and backups**, clearing history removes favorites
  or recovery copies only if you also select them. Open documents keep their
  recovery copies.
- **Received files.** When another app shares a file with Cayson Office, it
  keeps a local copy in `received/` so you can reopen it. Clearing received
  copies in **Settings → Storage and backups** removes their Recent entries
  except for the open document. Copies in Favorites, open files and files
  being opened are kept. The app removes a copy when no list or open operation
  needs it. The original stays in the sending app.
- **Recovery copies and HWP backups.** The app keeps unsaved edits in
  `recovery/`. It skips recovery for HWP, Word, Excel, PowerPoint and PDF
  files opened with a password. It also skips presentations larger than
  48 MiB when their audio or video is loaded separately. Before the first
  overwrite of an HWP or HWPX file, the app backs up the original in
  `hwp-backups/`. It keeps up to 20 backups.
- **Images.** The image editor saves a copy on first save and strips camera
  and location metadata when encoding the image. A local PNG recovery copy
  can include a crop or pen strokes still being edited.
- **Saved signatures.** Remembering signatures on this device is on by
  default. Tapping **Place** can save your drawing or signature image in
  local WebView storage before you put it in the document. Cancelling
  placement leaves the saved copy there. To skip saving, turn remembering
  off before tapping **Place**. The shared list holds up to ten signatures
  across editors. A new signature replaces the oldest when the list is full.
  The app does not upload the list. To delete a saved signature, use the ×
  beside it or go to **Settings → Storage and backups → My signatures** and
  confirm. Signatures already in documents stay intact.
- **AI conversations** (`ai-chats/`): what you and the AI wrote about a document,
  the selected text a message was about, and the names of the steps the AI took,
  kept with the document so you can go on later. The last 100 documents are kept.
  Images you attached and what the AI's tools read are not kept, and nothing is
  kept for a document opened with a password or a distribution document, or for
  a new document you have not saved yet. Word conversations for files with
  hiding marks stay in memory only while the file is open. The folder is left out of device
  backups. A new chat deletes the document's conversation, deleting the file in
  the app deletes it too, and **Settings → Storage and backups** deletes all of them. When
  you go on with a conversation, it is sent to the AI you use, as it is while
  you chat.
- **Voice notes** (`voice/` in the app's private data directory): recordings,
  copies of the audio files you open, and their text until you save the note, a
  copy of a note while it is open or until its file was written completely, and
  the speech models once you downloaded them. A recording you have not saved
  stays until you delete it or uninstall the app. The folder is left out of
  device backups. Nothing by which a voice could be recognised is stored.
  A recording made in a PDF also lies here until the PDF is saved with it, and
  while you listen to one, a copy of its sound does; that copy is deleted when
  you stop listening, or at the latest when the app starts again.
- **Handwriting models** (Android): the recognition models you downloaded, kept
  by Google ML Kit in the app's private storage.
- **AI settings and keys.** The app keeps non-secret settings in
  `ai-settings.json` and `ai-tool-settings.json`. It encrypts API keys in
  `secrets/` with AES-256-GCM using a device master key stored in Android
  Keystore or iOS Keychain. Saved API keys stay out of the WebView.
- **In-progress scan bundles** (`scan-drafts/` in the app's private data
  directory): original photos you captured or imported in Document Scan, page
  edit settings, cached processed pages, and cached on-device text recognition
  results, kept locally so you can resume a scan later. They never leave your
  device, are excluded from device backups (Android backup rules and iOS
  `isExcludedFromBackup`), and can be deleted individually or cleared all at
  once in **Settings → Storage and backups**. Temporary scan bundles used when inserting
  scanned pages into an open PDF are removed when you close the flow and on
  launch.
- **Temporary working files, scan sessions, print staging, share copies, and thumbnail cache**
  (`ieum-tmp/` and `shared/` in the app's cache directory): temporary scanned
  pages (`ieum-tmp/scan/<session>/`, removed immediately when you close Document
  Scan and cleaned on launch), temporary print PDFs
  (`ieum-tmp/print/`, removed when the print job finishes and on launch),
  PDFs being exported from HWP documents (`shared/held-<id>/`, removed when you
  close the result sheet or the export fails, and on launch), temporary PDF
  share copies (`shared/pdf-<id>/`, cleaned on error, on the first launch a day
  after they were made because the receiving app may still be reading them, or
  via **Settings → Storage and backups**), temporary multi-document search staging files
  (`ieum-tmp/search/`, removed immediately after each file is read and on
  launch), and local document preview thumbnails
  (`ieum-tmp/thumbs/`, capped in count and size, never written for
  password-protected or distribution documents, and evicted when you remove a
  file from recent or favorites or delete it). All temporary files can also be
  cleared via **Settings → Storage and backups**.
- **Local multi-document search index and keyword presets**
  (`search-index/` and `search-presets.json` in the app's private data
  directory): compressed extracted text cached on demand when you search across
  linked folders or device documents, so repeat searches run faster. The index
  never leaves your device, is excluded from OS cloud backups (Android backup
  rules and iOS `isExcludedFromBackup`), is never cached for password-protected
  or distribution documents, is strictly isolated from AI features (AI never
  reads the search index), is removed automatically when you unlink a folder or
  after 30 days of inactivity (with 128 MiB LRU eviction), and can be cleared
  at any time via **Settings → Storage and backups**.

Under **Settings → Storage and backups**, you can delete recovery copies,
temporary files, search index data, HWP backups and saved AI chats.
Uninstalling the app removes its private data from the device.

On **Android**, the app's private data is excluded from Google backup and from
device-to-device transfer, so uninstalling removes it for good and a reinstall
starts empty. On **iOS**, app data follows your device backup except for the
exclusions listed above. Sealed API keys and the Solar Free token cannot be
decrypted on another device because the Keychain master key stays on the
original device. If sealed keys can no longer be decrypted, the app deletes
only those unreadable entries, keeps your non-secret AI settings and asks
you once to connect again.

## Builds from source and forks

This page describes the code in this repository. A build that someone else
made from modified code can behave differently; the party that distributes it
is responsible for saying so.

## Questions

Open an issue at
[github.com/Cayson-Choi/cayson-office-releases/issues](https://github.com/Cayson-Choi/cayson-office-releases/issues).
For a suspected security problem, follow [SECURITY.md](SECURITY.md) instead.
