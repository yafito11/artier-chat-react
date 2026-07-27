# T-046: Sandbox Manager (Container Lifecycle + Screenshot Capture)

**Tier:** post-mvp
**Status:** belum-mulai
**Modul:** claw
**Kategori:** integration
**Dependency:** T-005
**Library/versi terkait:** Podman REST API atau dockerode, Playwright atau Puppeteer
**Referensi desain:** tidak ada

## Deskripsi
Manager untuk lingkungan sandbox computer use: start container (headless browser atau desktop environment), capture screenshot, execute aksi (click, type, scroll), stop container. Container terisolasi di network terbatas.

## File yang boleh disentuh
- `services/sandbox/src/sandbox-manager.ts`
- `services/sandbox/src/container-lifecycle.ts`
- `services/sandbox/src/screenshot-service.ts`

## Definisi Selesai
- [ ] `startSandbox()` → pull image, start container, return session ID
- [ ] `captureScreenshot(sessionId)` → return base64 PNG
- [ ] `executeAction(sessionId, action)` → click(x,y), type(text), scroll(dx,dy)
- [ ] `stopSandbox(sessionId)` → force stop + cleanup container
- [ ] Timeout: auto-kill setelah 30 menit
