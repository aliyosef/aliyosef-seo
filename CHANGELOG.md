# Changelog · سجل التغييرات

## 1.2.0 · 13 Dec 2026 · 13 كانون الأول 2026

- New name: the platform is now **rankevon.** (Beyond SEO. Beyond Search.). The README, the skill descriptions, the plugin display name, and the report byline and footer use it.
- Unchanged on purpose: the repository (`aliyosef/aliyosef-seo`), the plugin and marketplace id (`aliyosef-seo`), the MCP server name and its address (`https://seo.aliyosef.com/mcp`), and the skill links on aliyosef.com. Existing installs keep working without any change.
- competitor-analysis and competitive-landscape now read the platform traffic index: `traffic_domain` (owner-verified figures, or an estimate always shown as a range with its confidence), `traffic_benchmarks` (anonymous sector and country medians, with empty cells handled) and `traffic_accuracy` (median error, quoted only once the test has enough sites). While estimates are switched off or still being calibrated, the skills say so instead of giving a number.

الاسم الجديد للمنصة <bdi dir="ltr">rankevon.</bdi> (Beyond SEO. Beyond Search.) في الوصف والتقارير والدليل، مع بقاء المعرّفات والروابط الفنية كما هي. ومهارتا تحليل المنافس وخريطة المنافسة تقرآن مؤشر الزيارات في المنصة: رقم موثّق أو نطاق تقديري مع درجة الثقة، ومعايير القطاع، ووسيط الخطأ حين يتوفر.

## 1.1.0 · 12 Dec 2026 · 12 كانون الأول 2026

- Plan allowance instead of a balance: before a paid run, skills read `planAllowance` from `whoami` and say what the plan has left (limit, used, remaining, renewal date). The dollar cost of each run still comes from `costUsd` and the cost ceilings. No skill expects a dollar balance any more.
- Every call to the server now counts toward the plan's limits, so skills read saved and cached data first and never repeat a call they already have the answer to.
- rank-tracking: keyword picker starts from `get_rank_keyword_suggestions` (crawl and saved keywords only, no Google data); schedule and archive with `set_rank_tracker_schedule` and `set_rank_tracker_archived`, with a fallback to the tracker page when those tools are not available yet.
- brand-radar: reads aliases, tone, intent and share of voice from `get_brand_radar`, and saves brand aliases with `set_brand_radar_aliases` after asking.
- `get_search_opportunities` and `get_suggested_keywords` are no longer used anywhere: they carry Google data and the server blocks them.

حدود الباقة بدل الرصيد، وكل طلب يُحتسب من الباقة فتقرأ المهارات المحفوظ أولاً، وأدوات جديدة لتتبع الترتيب ورادار العلامة، وإيقاف أداتين تحملان بيانات Google.

## 1.0.0 · 12 Dec 2026 · 12 كانون الأول 2026

First release.

- 15 skills: seo-coach, seo-project-setup, seo-audit, keyword-research, keyword-clustering, competitive-landscape, competitor-analysis, local-seo, rank-tracking, backlink-profile, link-prospecting, ai-prompt-research, ai-visibility-audit, brand-radar, seo-report.
- Arabic first: Levantine, Gulf, Iraqi and Egyptian keyword variants, and right-to-left reports.
- Ten default markets, with Saudi Arabia as the default when none is named.
- Dollar cost shown before any paid step, one approval, and a hard cap.
- Search Console and Google Analytics data never pass through the AI model.
- Plugin for Claude Code, Codex and Cursor, plus `npx skills` and single-skill zips for Claude desktop.

الإصدار الأول: 15 مهارة، عربية أولاً، التكلفة بالدولار قبل أي إنفاق مع سقف صارم، وبيانات Google لا تمر عبر نموذج الذكاء الاصطناعي.
