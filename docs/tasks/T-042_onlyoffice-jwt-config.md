# T-042: OnlyOffice MCP Server (Wrapper — fill_template, convert, dll)

**Tier:** post-mvp
**Status:** belum-mulai
**Modul:** claw
**Kategori:** integration
**Dependency:** T-004, T-009
**Library/versi terkait:** OnlyOffice Document Server (image onlyoffice/documentserver), jsonwebtoken, MCP SDK (Node.js/TypeScript)
**Referensi desain:** ui_design/onlyoffice-document-preview.html

## Deskripsi
Bangun MCP server custom sebagai wrapper di atas OnlyOffice Document Builder API. Server ini expose tools level-tinggi (fill_template, create_document, convert_document, edit_presentation, extract_content, execute_builder_script) yang bisa dipanggil oleh Artier Claw sebagai MCP client. Juga handle JWT signing untuk editor embed.

Container terpisah dari Document Server — di network `onlyoffice-network`.

## File yang boleh disentuh
- `services/onlyoffice-mcp/src/server.ts` (MCP server entry)
- `services/onlyoffice-mcp/src/tools/` (masing-masing tool)
- `services/onlyoffice-mcp/src/doc-builder.ts` (Document Builder API wrapper)
- `services/onlyoffice-mcp/src/jwt.ts` (JWT signing)

## Definisi Selesai
- [ ] MCP server listening dengan tool list via `list_tools`
- [ ] Tool `fill_template`: load docx/pptx template, search & replace placeholders, save as new file
- [ ] Tool `create_document`: generate docx/xlsx/pptx dari Office JS script
- [ ] Tool `convert_document`: docx↔pdf, pptx↔pdf, docx→html, docx→markdown
- [ ] Tool `edit_presentation`: ganti konten slide, update chart, add slide
- [ ] Tool `extract_content`: read text/tables dari dokumen
- [ ] Tool `execute_builder_script`: raw Document Builder API passthrough
- [ ] JWT signing: generate token untuk embed editor (digunakan T-043)
- [ ] Dokumentasi tool + parameter tiap tool
