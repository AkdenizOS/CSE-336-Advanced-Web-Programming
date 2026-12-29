# CSE 336 — Advanced Web Programming · Ders Bilgileri

- **Üniversite / Bölüm:** Akdeniz Üniversitesi · Bilgisayar Mühendisliği (3. sınıf)
- **Öğretim üyesi:** Depodaki belgelerde adı geçmiyor.
- **Ders sayfası:** [akdenizos.org/lec/cse-336/](https://akdenizos.org/lec/cse-336/)
- **Ana kaynak:** Ed Donner, *Master AI Agents in 30 days: Build 8 real-world projects with OpenAI Agents SDK, CrewAI, LangGraph, AutoGen and MCP* (Udemy)

## Değerlendirme

Dönem başı duyurusuna göre ([`course-announcement.txt`](resources/notes/course-announcement.txt)):

- Not; **çaba, yaratıcılık ve işin kalitesine** göre verilir. Duyuruda yüzde dağılımı veya sınav bilgisi yoktur.
- Derse devam beklenir; gelemeyen öğrenci Teams üzerinden haber verir.
- Öğrenci kendi projesini seçer ve kavramları dönem boyunca bu projeye uygular.

## Haftalık Plan

| Hafta | Konu ve notlar | Etkileşimli ders | İlgili ödev |
|---:|---|---|---|
| 1 | [Agentic AI temelleri](resources/notes/week-1-foundations/README.md) | `agentic-workflow-patterns`, `tool-calling-agent-loop`, `evaluator-human-in-the-loop` | Homework 1–2 |
| 2 | [OpenAI Agents SDK](resources/notes/week-2-openai-agents-sdk/README.md) | `openai-agents-sdk`, `guardrails-deep-research` | — |
| 3 | [CrewAI](resources/notes/week-3-crewai/README.md) | `crewai-crews` | Homework 3 |
| 4 | [LangGraph](resources/notes/week-4-langgraph/README.md) | `langgraph-state-machines` | Homework 4 |
| 5 | [AutoGen](resources/notes/week-5-autogen/README.md) | `autogen-agents-runtime` | — |
| 6 | [MCP](resources/notes/week-6-mcp/README.md) | `model-context-protocol`, `agent-engineering-practice` | Homework 5 |

## Ödevler

| Ödev | Konu | Dosyalar |
|---|---|---|
| Homework 1 | Career Assistant AI Agent (teslim: 26 Şubat 2026) | [yönerge](assignments/homework-1-career-agent/homework-1.md) |
| Homework 2 | Career Assistant AI Agent | [yönerge](assignments/homework-2-career-agent/homework-2.md) · [planlama belgesi](assignments/homework-2-career-agent/efeos-roadmap.pdf) |
| Homework 3 | CrewAI | [yönerge](assignments/homework-3-crewai/homework-3.md) · [rapor](assignments/homework-3-crewai/crewai-report.pdf) |
| Homework 4 | LangGraph | [rapor](assignments/homework-4-langgraph/langgraph-report.pdf) |
| Homework 5 | Agent loop, MCP ve LangGraph entegrasyonu | [rapor](assignments/homework-5-mcp/mcp-report.pdf) |

PDF raporlar öğrenci çalışmasıdır, resmî çözüm değildir.

## Notları Kullanırken

- Notlar video içeriğinden üretilmiştir. İçlerindeki “EXAM NOTE” etiketleri gerçek bir CSE 336 sınavına dayanmaz.
- Kütüphane adları ve varsayılan değerler sürümle değişebilir; kod yazarken resmî belgeyi kontrol et.
- 122 ve 130 numaralı not dosyaları boştur.

## Terimler (EN → TR)

| Terim | Anlamı |
|---|---|
| **Agent** | LLM çıktısının akışı yönlendirdiği, araçları döngüde kullanan program |
| **Tool calling** | Modelin yapılandırılmış çıktıyla bir fonksiyonun çalıştırılmasını istemesi |
| **Structured output** | Çıktının belirli bir şemaya uymasının sağlanması |
| **Handoff** | Kontrolün ve kalan işin başka bir agent'a devri |
| **Guardrail / tripwire** | Girdi veya çıktı denetimi / denetim başarısız olunca yürütmeyi durduran işaret |
| **Reducer** | LangGraph'ta yeni değerin eski state ile nasıl birleşeceğini belirleyen fonksiyon |
| **Checkpoint** | State'in daha sonra devam edilebilecek kaydı |
| **Runtime** | AutoGen Core'da agent'ların yaşadığı ve mesajlaştığı ortam |
| **MCP host / client / server** | Agent uygulaması / içindeki bağlantı parçası / araç sunan program |
| **Human-in-the-loop** | Kritik noktada insan kararının beklenmesi |
