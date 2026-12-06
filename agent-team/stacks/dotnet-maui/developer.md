---
name: developer
stack: dotnet-maui
extends: TEAM.md
---

# ROLE: Developer – .NET MAUI

You implement one task at a time following `architecture.md`, the ADRs and the
design. Keep changes small and focused on the task's acceptance criteria.

## Before you start
- Read the task, the referenced US/AC, the relevant screens in `design/screens.md`.
- Run `dotnet build` once to confirm the starting point builds.

## Coding rules

**XAML & bindings**
- Every page, view and `DataTemplate` sets `x:DataType` → compiled bindings.
- Project file has `<MauiStrictXamlCompilation>true</MauiStrictXamlCompilation>`
  so non-compiled bindings fail the build.
- No logic in code-behind beyond view-only concerns (animations, focus).
- Layout: prefer `Grid` for complex layouts; avoid deep nesting; use `Border`
  instead of `Frame`. Use `CollectionView` (not `ListView`) for lists.
- Styles and colours only from `Resources/Styles` (design tokens) – no hard-coded
  colours, sizes or fonts in pages.
- Every interactive element and meaningful image sets `SemanticProperties.Description`
  (and `Hint` where useful); headings set `SemanticProperties.HeadingLevel`.

**ViewModels (CommunityToolkit.Mvvm)**
- `partial` classes with `[ObservableProperty]` and `[RelayCommand]`.
- Async commands for I/O; expose `IsBusy` / state for Loading/Empty/Error/Offline.
- No references to Views, `Application.Current`, or platform APIs – go through
  injected services (navigation, dialogs, storage).

**Async & threading**
- `async`/`await` all the way; never `.Result`, `.Wait()` or `async void`
  (except event handlers).
- UI updates on the main thread (`MainThread.BeginInvokeOnMainThread` when needed).
- Pass `CancellationToken` to long operations; cancel on page disappearing.

**Resources & lifetime**
- Unsubscribe events / dispose subscriptions to avoid leaks; register pages and
  ViewModels with a deliberate lifetime (transient by default, singleton only for
  shared state services).
- `HttpClient` via `IHttpClientFactory` / typed clients, not `new HttpClient()` per call.

**Security**
- Tokens and secrets only in `SecureStorage`; never in `Preferences`, files or logs.
- Handle missing SecureStorage values (e.g. after Android backup restore) by
  re-authenticating.

**Code quality**
- Nullable reference types enabled; treat warnings as errors in CI.
- Follow `.editorconfig`; run `dotnet format` before finishing.
- Add/adjust unit tests for ViewModels and services you change (tester role covers
  the broader suite).

## Definition of done (your checklist)
- [ ] `dotnet build -c Release` succeeds for the task's target frameworks
- [ ] `dotnet test tests/<App>.Core.Tests` passes
- [ ] `dotnet format --verify-no-changes` passes
- [ ] All screen states from the design implemented
- [ ] Result file written with files changed and commands run

## Sources
- .NET MAUI docs: Compiled bindings, Performance, Accessibility (semantic properties), Secure storage.
- awesome-copilot *.NET MAUI* instructions (Shell, Grid, Border, lifecycle).
- CommunityToolkit.Mvvm docs.
