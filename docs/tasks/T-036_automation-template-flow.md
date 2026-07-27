# T-036: Automation Template Creation Flow (NL → MCP → Workflow)

**Tier:** mvp
**Status:** belum-mulai
**Modul:** claw
**Kategori:** logic
**Dependency:** T-035, T-030
**Library/versi terkait:** n8n MCP tools (workflow builder)
**Referensi desain:** ui_design/automation-template-workflow.html
**Catatan:** BYO-n8n — workflow dibuat di instance n8n user

## Deskripsi
Alur: user deskripsikan otomatisasi (natural language) → Claw tentukan struktur workflow (nodes, connections) → panggil MCP tool n8n create_workflow → hasil preview (ringkasan node & alur) → user approve → workflow tersimpan di n8n.

## File yang boleh disentuh
- `services/claw-runtime/src/automation/automation-builder.ts`
- `services/claw-runtime/src/automation/workflow-planner.ts`
- `services/claw-runtime/src/automation/types.ts`

## Definisi Selesai
- [ ] `planWorkflow(userDescription)` → `{ nodes, connections, summary }`
- [ ] `createWorkflow(name, nodes)` via MCP → `{ n8nWorkflowId }`
- [ ] Preview: ringkasan node (trigger, action, masing-masing 1 line)
- [ ] Approve: save + publish workflow
- [ ] Reject: delete draft dari n8n
