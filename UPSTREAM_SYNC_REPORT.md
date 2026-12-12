# 外部 Skill 同步与修正报告

检查周期（北京时间）：2026-W50

覆盖 registry 中全部外部 Skill；自研 Skill 不在自动替换范围内。
该文件由 GitHub Actions 生成，只有候选通过 CI 并合并到 master 才视为同步成功。

| Skill | 结果 | 上次同步 commit | 本次同步 commit | 变更文件 |
|---|---|---|---|---:|
| academic-niceslides | 无变化 | 0e999d9ce57c | 0e999d9ce57c | 0 |
| archify | 已同步 | 3dccf8168893 | e49d268e89f1 | 209 |
| ask-matt | 已同步 | 72188b29f453 | 26fa27ad6814 | 1 |
| caveman | 无变化 | 3dc497a7f858 | 3dc497a7f858 | 0 |
| code-review | 无变化 | 72188b29f453 | 72188b29f453 | 0 |
| codebase-design | 无变化 | abeeaf95660b | abeeaf95660b | 0 |
| deep-research | 已同步 | 62f5c2a0e66d | 8eb86695f626 | 2 |
| design-taste-frontend | 无变化 | f6b76575f949 | f6b76575f949 | 0 |
| diagnosing-bugs | 无变化 | abeeaf95660b | abeeaf95660b | 0 |
| domain-modeling | 无变化 | 72188b29f453 | 72188b29f453 | 0 |
| frontend-design | 无变化 | ca45fc496a34 | ca45fc496a34 | 0 |
| grill-me | 无变化 | abeeaf95660b | abeeaf95660b | 0 |
| grill-with-docs | 无变化 | abeeaf95660b | abeeaf95660b | 0 |
| grilling | 已同步 | 72188b29f453 | 26fa27ad6814 | 1 |
| gsap-core | 无变化 | aed9cfd32777 | aed9cfd32777 | 0 |
| gsap-frameworks | 无变化 | aed9cfd32777 | aed9cfd32777 | 0 |
| gsap-performance | 无变化 | aed9cfd32777 | aed9cfd32777 | 0 |
| gsap-plugins | 无变化 | aed9cfd32777 | aed9cfd32777 | 0 |
| gsap-react | 无变化 | aed9cfd32777 | aed9cfd32777 | 0 |
| gsap-scrolltrigger | 无变化 | aed9cfd32777 | aed9cfd32777 | 0 |
| gsap-timeline | 无变化 | aed9cfd32777 | aed9cfd32777 | 0 |
| gsap-utils | 无变化 | aed9cfd32777 | aed9cfd32777 | 0 |
| handoff | 已同步 | abeeaf95660b | 26fa27ad6814 | 1 |
| humanizer | 无变化 | b48c832f0f80 | b48c832f0f80 | 0 |
| impeccable | 已同步 | 160d91b47482 | b1f13fb119aa | 29 |
| implement | 无变化 | 72188b29f453 | 72188b29f453 | 0 |
| implement-spec | 已同步 | 72188b29f453 | 26fa27ad6814 | 1 |
| improve-codebase-architecture | 无变化 | 72188b29f453 | 72188b29f453 | 0 |
| lieflat-charts | 无变化 | 4b4e75bde11c | 4b4e75bde11c | 0 |
| mermaid-diagrams | 无变化 | 3027f20f3181 | 3027f20f3181 | 0 |
| playwright | 无变化 | 49f948faa925 | 49f948faa925 | 0 |
| pr | 无变化 | abeeaf95660b | abeeaf95660b | 0 |
| prototype | 无变化 | 72188b29f453 | 72188b29f453 | 0 |
| research | 无变化 | abeeaf95660b | abeeaf95660b | 0 |
| retro | 无变化 | 72188b29f453 | 72188b29f453 | 0 |
| setup-matt-pocock-skills | 已同步 | 72188b29f453 | 26fa27ad6814 | 1 |
| shadcn | 已同步 | f171c8ffcd10 | c666d3cf934d | 2 |
| skill-creator | 无变化 | b9e19e6f4477 | b9e19e6f4477 | 0 |
| tdd | 已同步 | abeeaf95660b | 26fa27ad6814 | 1 |
| teach | 已同步 | abeeaf95660b | 26fa27ad6814 | 2 |
| to-questionnaire | 无变化 | abeeaf95660b | abeeaf95660b | 0 |
| to-spec | 无变化 | abeeaf95660b | abeeaf95660b | 0 |
| to-tickets | 无变化 | 72188b29f453 | 72188b29f453 | 0 |
| triage | 无变化 | abeeaf95660b | abeeaf95660b | 0 |
| wait-what | 无变化 | abeeaf95660b | abeeaf95660b | 0 |
| wayfinder | 无变化 | 72188b29f453 | 72188b29f453 | 0 |
| web-design-guidelines | 无变化 | 5a37a6329fba | 5a37a6329fba | 0 |
| wizard | 无变化 | 72188b29f453 | 72188b29f453 | 0 |
| writing-for-agents | 无变化 | abeeaf95660b | abeeaf95660b | 0 |

## 文件变更

### archify

上游提交：[e49d268e89f10970039b2e14975a2da39720fa73](https://github.com/tt-a1i/archify/commit/e49d268e89f10970039b2e14975a2da39720fa73)

| 文件路径 | 变化 |
|---|---|
| SKILL.md | modified |
| assets/template.html | modified |
| bin/archify.mjs | modified |
| bin/cli/artifact-commands.mjs | added |
| bin/cli/browser-evidence.mjs | added |
| bin/cli/compare-command.mjs | added |
| bin/cli/delivery-command.mjs | added |
| bin/cli/delivery-journal.mjs | added |
| bin/cli/delivery-ownership.mjs | added |
| bin/cli/delivery-paths.mjs | added |
| bin/cli/delivery-provenance.mjs | added |
| bin/cli/delivery-target-state.mjs | added |
| bin/cli/delivery-transaction.mjs | added |
| bin/cli/finalize-command.mjs | added |
| bin/cli/maintenance-commands.mjs | added |
| bin/cli/runtime.mjs | added |
| bin/cli/staging.mjs | added |
| bin/finalize.mjs | modified |
| bin/visual-check-browser.mjs | added |
| bin/visual-check-constants.mjs | added |
| bin/visual-check-diagnostics.mjs | added |
| bin/visual-check-failure.mjs | added |
| bin/visual-check-metrics.mjs | added |
| bin/visual-check-observation.mjs | added |
| bin/visual-check-paths.mjs | added |
| bin/visual-check-run.mjs | added |
| bin/visual-check-state.mjs | added |
| bin/visual-check-transaction.mjs | added |
| bin/visual-check.mjs | modified |
| delta/architecture-delta.mjs | modified |
| examples/event-stream.dataflow.json | modified |
| examples/product-analytics.dataflow.json | modified |
| examples/web-app.architecture.json | modified |
| explainer/browser-check.mjs | modified |
| explainer/charts.mjs | modified |
| explainer/check.mjs | modified |
| explainer/diagrams.mjs | modified |
| explainer/page-bundle.mjs | modified |
| explainer/parse.mjs | modified |
| explainer/patch.mjs | modified |
| explainer/prepare.mjs | modified |
| explainer/reader.js | modified |
| explainer/render.mjs | modified |
| explainer/sources.mjs | modified |
| explainer/validate.mjs | modified |
| locales/README.md | modified |
| locales/manifest.json | modified |
| locales/th.json | added |
| modules/code-analysis/ARCHITECTURE.md | modified |
| modules/code-analysis/README.md | modified |
| modules/code-analysis/bin/check.mjs | modified |
| modules/code-analysis/bin/serve.mjs | modified |
| modules/code-analysis/bin/task.mjs | modified |
| modules/code-analysis/bin/verify-change.mjs | modified |
| modules/code-analysis/core/source-range.mjs | modified |
| modules/code-analysis/docs/EXTERNAL-DIAGNOSTICS.md | modified |
| modules/code-analysis/docs/TECH-GUIDE.md | modified |
| modules/code-analysis/docs/USAGE.md | modified |
| modules/code-analysis/evaluate/index.mjs | modified |
| modules/code-analysis/evaluate/rules/coupling/hub.mjs | modified |
| modules/code-analysis/extract/go/index.mjs | modified |
| modules/code-analysis/extract/index.mjs | modified |
| modules/code-analysis/extract/java/index.mjs | modified |
| modules/code-analysis/extract/py/index.mjs | modified |
| modules/code-analysis/extract/rust/index.mjs | modified |
| modules/code-analysis/extract/ts/imported-calls.mjs | modified |
| modules/code-analysis/extract/ts/index.mjs | modified |
| modules/code-analysis/extract/ts/snapshot-host.mjs | modified |
| modules/code-analysis/graphs/module.mjs | modified |
| modules/code-analysis/lib/analysis.mjs | modified |
| modules/code-analysis/lib/diagram-mapping.mjs | modified |
| modules/code-analysis/lib/question-calls.mjs | modified |
| modules/code-analysis/lib/question-incoming.mjs | modified |
| modules/code-analysis/lib/review.mjs | modified |
| modules/code-analysis/lib/snapshot.mjs | added |
| modules/code-analysis/lib/task.mjs | modified |
| modules/code-analysis/lib/verification-context.mjs | modified |
| modules/code-analysis/lib/verification-history.mjs | modified |
| modules/code-analysis/overlay/atlas.mjs | modified |
| modules/code-analysis/overlay/client/overlay.js | modified |
| modules/code-analysis/overlay/i18n.mjs | modified |
| modules/code-analysis/overlay/inject.mjs | modified |
| modules/code-analysis/overlay/page.mjs | modified |
| modules/code-analysis/schemas/semantics.mjs | modified |
| modules/code-analysis/test/adapter-inventory.test.mjs | added |
| modules/code-analysis/test/artifact-binding.test.mjs | added |
| modules/code-analysis/test/atlas.test.mjs | modified |
| modules/code-analysis/test/calls.test.mjs | modified |
| modules/code-analysis/test/check-coverage.test.mjs | modified |
| modules/code-analysis/test/comparability.test.mjs | modified |
| modules/code-analysis/test/duplicate-evidence.test.mjs | modified |
| modules/code-analysis/test/duplicates.test.mjs | modified |
| modules/code-analysis/test/evaluate.test.mjs | modified |
| modules/code-analysis/test/external-serve-review.test.mjs | modified |
| modules/code-analysis/test/external-task.test.mjs | modified |
| modules/code-analysis/test/external-workflow.test.mjs | modified |
| modules/code-analysis/test/extract-self.test.mjs | modified |
| modules/code-analysis/test/graphs.test.mjs | modified |
| modules/code-analysis/test/import-semantics.test.mjs | modified |
| modules/code-analysis/test/module-summary.test.mjs | modified |
| modules/code-analysis/test/overlay.test.mjs | modified |
| modules/code-analysis/test/question-incoming.test.mjs | modified |
| modules/code-analysis/test/source-range.test.mjs | added |
| modules/code-analysis/test/ts-snapshot.test.mjs | modified |
| modules/code-analysis/test/verification.test.mjs | modified |
| modules/code-analysis/test/workbench.test.mjs | modified |
| package-lock.json | modified |
| package.json | modified |
| pr/attach-common.mjs | modified |
| pr/attach-gitlab.mjs | modified |
| pr/attach.mjs | modified |
| pr/build.mjs | modified |
| references/authoring-contract.md | modified |
| references/authoring-defaults.md | modified |
| references/delivery-contract.md | modified |
| references/explainer-authoring.md | modified |
| renderers/architecture/architecture-boundaries.mjs | added |
| renderers/architecture/architecture-compiler.mjs | added |
| renderers/architecture/architecture-composition.mjs | added |
| renderers/architecture/architecture-output.mjs | added |
| renderers/architecture/architecture-placement.mjs | added |
| renderers/architecture/architecture-repairs.mjs | added |
| renderers/architecture/architecture-route-refinement.mjs | added |
| renderers/architecture/architecture-validation.mjs | added |
| renderers/architecture/automatic-placement-candidates.mjs | modified |
| renderers/architecture/automatic-placement.mjs | modified |
| renderers/architecture/crossed-leaf-placement.mjs | modified |
| renderers/architecture/frame-attachment-placement.mjs | modified |
| renderers/architecture/frame-lane-placement.mjs | modified |
| renderers/architecture/grid.mjs | modified |
| renderers/architecture/junction-placement.mjs | modified |
| renderers/architecture/render-architecture.mjs | modified |
| renderers/architecture/routing-finished.mjs | added |
| renderers/architecture/routing-geometry.mjs | added |
| renderers/architecture/routing-readability.mjs | added |
| renderers/architecture/routing.mjs | modified |
| renderers/architecture/structured-subtree-candidates.mjs | added |
| renderers/class/README.md | modified |
| renderers/class/render-class.mjs | modified |
| renderers/dataflow/README.md | modified |
| renderers/dataflow/dataflow-compiler.mjs | modified |
| renderers/dataflow/dataflow-labels.mjs | added |
| renderers/dataflow/dataflow-layout.mjs | added |
| renderers/dataflow/dataflow-proposals.mjs | added |
| renderers/dataflow/dataflow-repairs.mjs | added |
| renderers/dataflow/dataflow-routing.mjs | added |
| renderers/dataflow/dataflow-svg.mjs | added |
| renderers/dataflow/dataflow-validation.mjs | added |
| renderers/dataflow/joint-label-routing.mjs | modified |
| renderers/dataflow/render-dataflow.mjs | modified |
| renderers/dataflow/stage-rows.mjs | added |
| renderers/erd/erd-layout.mjs | added |
| renderers/erd/erd-routing.mjs | added |
| renderers/erd/erd-svg.mjs | added |
| renderers/erd/erd-validation.mjs | added |
| renderers/erd/render-erd.mjs | modified |
| renderers/explainer/render-explainer.mjs | modified |
| renderers/lifecycle/render-lifecycle.mjs | modified |
| renderers/sequence/render-sequence.mjs | modified |
| renderers/shared/arrowhead.mjs | modified |
| renderers/shared/atomic-output.md | modified |
| renderers/shared/automatic-labels.mjs | modified |
| renderers/shared/brand-marks.mjs | modified |
| renderers/shared/cli.mjs | modified |
| renderers/shared/desktop-readability.mjs | modified |
| renderers/shared/diagnostics.mjs | modified |
| renderers/shared/diagram-semantics.mjs | added |
| renderers/shared/engineering-profiles.mjs | modified |
| renderers/shared/generated-validators.mjs | modified |
| renderers/shared/geometry.mjs | modified |
| renderers/shared/i18n.mjs | modified |
| renderers/shared/layout-report.mjs | modified |
| renderers/shared/legend.mjs | modified |
| renderers/shared/node-collections.mjs | added |
| renderers/shared/reference-repair.mjs | added |
| renderers/shared/repair-text.mjs | added |
| renderers/shared/repository-evidence.mjs | modified |
| renderers/shared/route-crossings.mjs | modified |
| renderers/shared/route-proposal-clearance.mjs | added |
| renderers/shared/route-quality.mjs | modified |
| renderers/shared/spatial-grid.mjs | modified |
| renderers/shared/svg-bake.mjs | modified |
| renderers/shared/svg-export.mjs | modified |
| renderers/shared/svg-path-analysis.mjs | modified |
| renderers/shared/svg-semantics.mjs | added |
| renderers/shared/svg-tags.mjs | added |
| renderers/shared/text-fit.mjs | modified |
| renderers/timeline/render-timeline.mjs | modified |
| renderers/tree/render-tree.mjs | modified |
| renderers/waterfall/render-waterfall.mjs | modified |
| renderers/workflow/README.md | modified |
| renderers/workflow/render-workflow.mjs | modified |
| renderers/workflow/workflow-compiler.mjs | modified |
| renderers/workflow/workflow-layout.mjs | added |
| renderers/workflow/workflow-pins.mjs | added |
| renderers/workflow/workflow-placement-repair.mjs | modified |
| renderers/workflow/workflow-route-candidates.mjs | added |
| renderers/workflow/workflow-routing.mjs | added |
| renderers/workflow/workflow-svg.mjs | added |
| renderers/workflow/workflow-validation.mjs | added |
| schemas/README.md | modified |
| schemas/dataflow.schema.json | modified |
| scripts/check-render-output.mjs | modified |
| scripts/update-contract.mjs | modified |
| skill-release.json | modified |
| story/choreography-plan.mjs | modified |
| story/cli.mjs | modified |
| story/output.mjs | modified |
| story/tool.mjs | modified |

### ask-matt

上游提交：[26fa27ad68141638ee4bc87a99b37dbca79a13da](https://github.com/mattpocock/skills/commit/26fa27ad68141638ee4bc87a99b37dbca79a13da)

| 文件路径 | 变化 |
|---|---|
| SKILL.md | modified |

### deep-research

上游提交：[8eb86695f62632743b369bca8857c5b69bf86ace](https://github.com/Imbad0202/academic-research-skills/commit/8eb86695f62632743b369bca8857c5b69bf86ace)

| 文件路径 | 变化 |
|---|---|
| agents/report_compiler_agent.md | modified |
| agents/source_verification_agent.md | modified |

### grilling

上游提交：[26fa27ad68141638ee4bc87a99b37dbca79a13da](https://github.com/mattpocock/skills/commit/26fa27ad68141638ee4bc87a99b37dbca79a13da)

| 文件路径 | 变化 |
|---|---|
| SKILL.md | modified |

### handoff

上游提交：[26fa27ad68141638ee4bc87a99b37dbca79a13da](https://github.com/mattpocock/skills/commit/26fa27ad68141638ee4bc87a99b37dbca79a13da)

| 文件路径 | 变化 |
|---|---|
| SKILL.md | modified |

### impeccable

上游提交：[b1f13fb119aae2a19c84545bc2f57d71c6cd2a20](https://github.com/pbakaus/impeccable/commit/b1f13fb119aae2a19c84545bc2f57d71c6cd2a20)

| 文件路径 | 变化 |
|---|---|
| SKILL.md | modified |
| agents/impeccable_manual_edit_applier.toml | modified |
| reference/animate.md | modified |
| reference/audit.md | modified |
| reference/bolder.md | modified |
| reference/craft-floor.md | modified |
| reference/critique.md | modified |
| reference/degraded/manual-edit-applier.md | modified |
| reference/doctor.md | modified |
| reference/document.md | modified |
| reference/foundations.md | removed |
| reference/generate.md | modified |
| reference/hooks.md | modified |
| reference/init.md | modified |
| reference/live-setup.md | modified |
| reference/live.md | modified |
| reference/new-work-comp.md | modified |
| reference/new-work-world.md | modified |
| reference/new-work.md | modified |
| reference/operate.md | modified |
| reference/polish.md | modified |
| reference/routing.md | modified |
| reference/shape.md | modified |
| reference/visualize.md | modified |
| scripts/VERSION | modified |
| scripts/engine-checksums.txt | modified |
| scripts/impeccable | modified |
| scripts/impeccable.cmd | modified |
| scripts/live-browser.js | modified |

### implement-spec

上游提交：[26fa27ad68141638ee4bc87a99b37dbca79a13da](https://github.com/mattpocock/skills/commit/26fa27ad68141638ee4bc87a99b37dbca79a13da)

| 文件路径 | 变化 |
|---|---|
| SKILL.md | modified |

### setup-matt-pocock-skills

上游提交：[26fa27ad68141638ee4bc87a99b37dbca79a13da](https://github.com/mattpocock/skills/commit/26fa27ad68141638ee4bc87a99b37dbca79a13da)

| 文件路径 | 变化 |
|---|---|
| SKILL.md | modified |

### shadcn

上游提交：[c666d3cf934de461faf5ebfb24717cf06ab3bbd5](https://github.com/shadcn-ui/ui/commit/c666d3cf934de461faf5ebfb24717cf06ab3bbd5)

| 文件路径 | 变化 |
|---|---|
| design-system.md | modified |
| rules/ui-sdk.md | modified |

### tdd

上游提交：[26fa27ad68141638ee4bc87a99b37dbca79a13da](https://github.com/mattpocock/skills/commit/26fa27ad68141638ee4bc87a99b37dbca79a13da)

| 文件路径 | 变化 |
|---|---|
| SKILL.md | modified |

### teach

上游提交：[26fa27ad68141638ee4bc87a99b37dbca79a13da](https://github.com/mattpocock/skills/commit/26fa27ad68141638ee4bc87a99b37dbca79a13da)

| 文件路径 | 变化 |
|---|---|
| GLOSSARY-FORMAT.md | removed |
| LEARNING-RECORD-FORMAT.md | modified |
