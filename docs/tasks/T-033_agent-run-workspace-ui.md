# T-033: Agent Run Workspace UI (Progress, Thinking, Result)

**Tier:** mvp
**Status:** belum-mulai
**Modul:** claw
**Kategori:** ui
**Dependency:** T-028, T-006
**Library/versi terkait:** shadcn/ui (card, scroll-area, progress)
**Referensi desain:** ui_design/artier-claw-agent-workspace.html

## Deskripsi
Workspace untuk agent run: compose prompt → view progress via WebSocket (thinking steps, tool calls, results) → final result. Render tool calls (expandable), tool results, final response.

## File yang boleh disentuh
- `apps/web/app/dashboard/claw/page.tsx`
- `apps/web/components/claw/ClawWorkspace.tsx`
- `apps/web/components/claw/AgentRunTimeline.tsx`
- `apps/web/components/claw/ThinkingStep.tsx`

## Definisi Selesai
- [ ] Composer untuk prompt Claw
- [ ] Real-time timeline: thinking → tool_call → tool_result → text → done
- [ ] Tool call card: tool name + params (collapsible) + result (collapsible)
- [ ] Loading/thinking indicator per step
- [ ] Final result highlight (teks dan artifacts)
- [ ] Interrupt button untuk stop mid-run
