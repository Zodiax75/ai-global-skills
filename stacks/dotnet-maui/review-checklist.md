---
name: review-checklist
stack: dotnet-maui
extends: roles/code-reviewer.base.md
---

# CHECKLIST: Code review – .NET MAUI

Apply in addition to `roles/code-reviewer.base.md`.

## XAML & bindings
- [ ] Every page / view / `DataTemplate` has `x:DataType` (compiled bindings).
- [ ] `MauiStrictXamlCompilation` stays enabled; no string-path bindings left.
- [ ] No business logic in code-behind.
- [ ] No hard-coded colours, font sizes or spacing – resources/tokens only.
- [ ] `CollectionView` for lists; no deeply nested layouts; `Border` not `Frame`.
- [ ] Interactive elements have `SemanticProperties.Description`; UI-tested ones have `AutomationId`.

## MVVM & DI
- [ ] ViewModels have no references to Views, `Application.Current` or platform APIs.
- [ ] CommunityToolkit.Mvvm generators used consistently.
- [ ] New pages/ViewModels/services registered in `MauiProgram` with the right lifetime.
- [ ] No ViewModel-to-ViewModel references (use messenger/services).
- [ ] Navigation via Shell routes; parameters via query attributes, no static state.

## Async, threading, lifetime
- [ ] No `.Result`, `.Wait()`, `async void` (except event handlers).
- [ ] UI updated on the main thread; long operations accept `CancellationToken`.
- [ ] Event subscriptions removed / disposables disposed (no leaks).
- [ ] `HttpClient` via factory / typed client.

## States & UX
- [ ] Loading, empty, error and offline states implemented as designed.
- [ ] User input preserved on errors/navigation where the design says so.

## Platform & build
- [ ] Platform-specific code only in `Platforms/` or behind interfaces.
- [ ] Release build succeeds for all target frameworks in scope; no new warnings.
- [ ] New NuGet packages are trim-compatible (and AOT-compatible if NativeAOT is used).

## Tests
- [ ] ViewModel/service changes come with unit tests in `Core.Tests`.
- [ ] Tests reference the AC IDs they cover.
