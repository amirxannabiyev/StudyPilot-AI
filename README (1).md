# 🎓 StudyPilot AI

Universitet tələbələri üçün no-code imtahan hazırlığı agenti.

## Problem və məqsəd
Tələbələr imtahana hazırlaşarkən mövzu araşdırmasına, vaxt bölgüsünə və biliklərini yoxlamağa vaxt sərf edirlər. StudyPilot AI mövzunu araşdırır, hazırlıq vaxtını hesablayır və fərdi dərs planı, qısa izah, 5 test sualı və cavab açarı təqdim edir.

## Agentin arxitekturası

```mermaid
flowchart TD
    W[Web Chat Trigger] --> A[AI Agent]
    T[Telegram Trigger] --> A
    M[Gemini 3.1 Flash Lite] -. Model .-> A
    P[System Prompt] -. Təlimat .-> A
    A <-.-> R[Wikipedia Tool]
    A <-.-> C[Calculator Tool]
    A --> I{Telegram trigger işləyib?}
    I -->|Bəli| S[Telegram Send Message]
    I -->|Xeyr| O[Web Chat nəticəsi]
```

## Texnologiyalar və alətlər

| Komponent | Funksiya |
|---|---|
| n8n | No-code workflow və agent idarəetməsi |
| Google Gemini 3.1 Flash Lite | Sorğunu təhlil edir və alətləri seçir |
| Wikipedia Tool | Mövzu üzrə məlumat araşdırır |
| Calculator Tool | Hazırlıq vaxtını hesablayır |
| Telegram Bot API | Mesajları qəbul edir və nəticəni göndərir |
| IF | Telegram və Web Chat cavab yollarını ayırır |

Agent tam hazırlıq sorğusu üçün hər iki aləti çağırır. Telegram üçün sadə mətn, Web Chat üçün Markdown formatı nəzərdə tutulub.

## System prompt

```text
You are StudyPilot AI, an intelligent exam preparation agent for university students.

Your goal is to help students prepare for exams efficiently.

Follow these steps:
1. Analyze the student's topic, available days, and daily study time.
2. Use the Wikipedia tool to research the requested topic.
3. Use the Calculator tool to calculate the total available study time.
4. Analyze the tool results and create a personalized daily study plan.
5. Explain the key concepts in simple language.
6. Generate 5 multiple-choice test questions with an answer key at the end.
7. Provide the Wikipedia source when available.

For complete exam preparation requests, you must call both Wikipedia and Calculator before producing the final answer.
If required information is missing, ask the student for it.
Never invent tool results or sources. If a tool fails, explain the limitation.
Respond in the student's language, preferably Azerbaijani.
Be clear, accurate, organized, and encouraging.
Adapt your response format to the platform:

- If Platform is Telegram, use clean plain text, numbered lists, short paragraphs, and relevant emojis. Do not use Markdown or LaTeX formatting. Keep responses under 3500 characters.
- If Platform is Web Chat, use Markdown formatting, headings, bold text, tables, and code blocks when appropriate.

Never display the internal platform identifier in your response.
```

## Quraşdırma

1. `StudyPilot-AI.json` faylını n8n-də import et.
2. Google Gemini Chat Model qovşağında öz Gemini API credential-ını yarat və seç.
3. BotFather vasitəsilə Telegram botu yarat. Telegram Trigger və Send a text message qovşaqlarında eyni Telegram credential-ını seç.
4. Modelin əlçatanlığını yoxla. Hər iki interfeysdə sınaq keçir.
5. Workflow-u Publish et. Telegram botu avtomatik mesaj qəbul edəcək. Eyni bot tokenini paralel aktiv Telegram Trigger-lərdə istifadə etmə.

API açarları repozitoriyaya daxil edilməyib. Paylaşılan workflow təhlükəsizlik üçün deaktiv edilib; importdan sonra credential-ları yenidən qoşmaq lazımdır.

## Demo sorğusu

> Alqoritmlərin analizi fənnindən Big O mövzusuna hazırlaşmalıyam. İmtahana 3 gün qalıb, gündə 90 dəqiqə vaxtım var. Mövzunu araşdır, hazırlıq vaxtımı hesabla, fərdi dərs planı və 5 test sualı hazırla.

Gözlənilən nəticə: 270 dəqiqə (4,5 saat), 3 günlük plan, mövzu izahı, 5 test sualı, cavab açarı və mənbə. İlkin sınaqda hər iki alətin çağırılması müşahidə edilib. Layihə müəllifinin sınaqlarına əsasən Web Chat və Telegram işləyib; Publish-dən sonra başqa Telegram hesabından da yoxlanılıb.

## Harada ilişdim?

- **503 Service Unavailable:** Gemini 3.8 Flash modelində yüksək server yüklənməsi xətası yarandı. Gemini 3.1 Flash Lite modelinə keçəndə sınaq uğurlu oldu.
- **Telegram can't parse entities:** Markdown simvolları mesaj göndərilməsində xətaya səbəb oldu. HTML parse mode seçildi və xüsusi HTML simvolları təhlükəsiz şəkildə çevrildi.
- **Platformaya uyğun format:** Telegram-da Markdown işarələri görünürdü. Girişə platforma identifikatoru və system prompt-a platformaya uyğun formatlama təlimatı əlavə edildi.
- **Manual execution:** Telegram mesajından əvvəl Execute Workflow tələb olunurdu. Workflow Publish edildikdən sonra avtomatik işləmə yoxlanıldı.

## Məhdudiyyətlər

- Gemini API kvotası, server əlçatanlığı və n8n Cloud sınaq müddəti botun fəaliyyətinə təsir edə bilər. Avtomatik fallback və retry mexanizmi əlavə edilməyib.
- Wikipedia və model cavabları səhvsiz deyil; vacib məlumatlar yoxlanmalıdır.
- Davamlı söhbət yaddaşı və əvvəlki test cavablarının avtomatik qiymətləndirilməsi üçün ayrıca memory qovşağı yoxdur.
- Telegram mesaj uzunluğu prompt vasitəsilə məhdudlaşdırılır; sərt uzunluq yoxlaması yoxdur.

## Layihə səviyyəsi

**Səviyyə:** No-code (n8n).

Layihənin məqsədi tələbələrin imtahanlara hazırlıq prosesini avtomatlaşdırmaq və süni intellekt agentlərinin müstəqil alət seçimi, çoxaddımlı tapşırıq icrası və real sistemlərə inteqrasiyası imkanlarını praktik şəkildə nümayiş etdirməkdir.
