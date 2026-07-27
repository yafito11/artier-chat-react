# T-018: Artifact Rendering (Code, HTML, Markdown)

**Tier:** mvp
**Status:** belum-mulai
**Modul:** chat
**Kategori:** ui
**Dependency:** T-017
**Library/versi terkait:** shadcn/ui (tabs), highlight.js or @shikijs, DOMPurify
**Referensi desain:** ui_design/artier-chat-media-generation.html (code block preview)

## Deskripsi
Parse AI response, detect code blocks / HTML artifacts / markdown. Render dengan syntax highlight + preview button. HTML artifact render di iframe sandboxed.

## File yang boleh disentuh
- `apps/web/components/chat/MessageContent.tsx`
- `apps/web/components/chat/CodeBlock.tsx`
- `apps/web/components/chat/HtmlPreview.tsx`
- `apps/web/components/chat/MarkdownRenderer.tsx`

## Definisi Selesai
- [ ] Code block: syntax highlight + language label + copy button + preview toggle
- [ ] HTML artifact: sandboxed iframe + toggle view
- [ ] Markdown: rendered dengan GFM styling
- [ ] Safe: DOMPurify untuk HTML, no script execution di iframe
