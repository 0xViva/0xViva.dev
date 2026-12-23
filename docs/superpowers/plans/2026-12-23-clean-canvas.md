# Clean Canvas Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Strip all Tailwind CSS, classes, inline styles, and page content into a clean semantic HTML canvas on branch `clean-canvas` while preserving assets, components, and GitHub logic.

**Architecture:** Keep the Go + Echo + templ application and all data/component code intact. Remove presentational CSS and markup from templates, replace the home body with an empty Layout wrapper, and drop Tailwind from the local/container build pipelines.

**Tech Stack:** Go, Echo, templ, HTMX, Tailwind v4 (being removed).

**Spec:** `docs/superpowers/specs/2026-12-23-clean-canvas-design.md`

## Global Constraints
- Work on local branch `clean-canvas`; do not modify `master`.
- Keep `assets/`, `github/`, `ui/`, `main.go` logic, components, and env variables.
- Output HTML must have no `class`, `style`, or decorative overlay elements.
- No Tailwind import or compile step remains.

## Review Focus
- Home route still compiles and renders a valid empty HTML page.
- `/style/input.css` is still served/available and cache-busting link remains valid.
- Repo components compile without class/style attributes and keep all template logic.
- Build configs no longer invoke a missing `tailwindcss` binary.

---

### Task 1: Clear templates and styles

**Files:**
- Modify: `views/home.templ`, `views/layout.templ`, `components/header.templ`, `components/footer.templ`, `components/repo_card.templ`, `components/repo_container.templ`, `components/repo_error.templ`, `components/form.templ`, `components/submitted.templ`, `components/failed.templ`
- Modify: `style/input.css` (remove `style/output.css`)
- Regenerate: `views/*_templ.go`, `components/*_templ.go`

- [ ] **Step 1:** Empty `style/input.css` and remove stale `style/output.css`.
- [ ] **Step 2:** Strip `class`/`style` attributes from all `.templ` files; remove layout decorative overlay divs and color meta tags.
- [ ] **Step 3:** Replace `views/home.templ` body with an empty Layout call.
- [ ] **Step 4:** Run `templ generate` and `go build ./...`.

### Task 2: Remove Tailwind from build pipeline

**Files:**
- Modify: `Taskfile.yaml`, `.air.toml`, `Dockerfile`, `components/footer.templ`, `readme.md`

- [ ] **Step 1:** Remove Tailwind commands/stages from Taskfile, Air, Dockerfile; copy empty `style/input.css` to `/style/input.css` in the image.
- [ ] **Step 2:** Remove Tailwind references from footer/readme.
- [ ] **Step 3:** Verify `go test ./github ./ui ./components ./views`, `go build .`, `templ generate`, and a quick local host check of `/`. (The ignored `tmp/fixture` references old components, so root `go test ./...` is not a clean signal.)

### Task 3: Commit
- [ ] Commit docs and changes on `clean-canvas`.
