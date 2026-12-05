# Classes Catalog (app/)

Source: `grep -RIn "class " app` and method grep.

| Class | File | Responsibility | Key methods |
|---|---|---|---|
| App\Platform\AI\AIGateway | `app/Platform/AI/AIGateway.php` | AI orchestration | __construct, ask, handleQueryIntent, handleFunctionIntent, handleAnalysisIntent, handleChatIntent, isSafeSql |
| App\Platform\AI\IntentClassifier | `app/Platform/AI/IntentClassifier.php` | Intent classification | __construct, classify |
| App\Platform\AI\ContextManager | `app/Platform/AI/ContextManager.php` | Build business context | getSystemContext |
| App\Platform\AI\MemoryManager | `app/Platform/AI/MemoryManager.php` | Session chat memory | getHistory, append, clear |
| App\Platform\AI\ModelRouter | `app/Platform/AI/ModelRouter.php` | Task->model routing | __construct, getModelForTask |
| App\Platform\AI\OpenRouterProvider | `app/Platform/AI/OpenRouterProvider.php` | OpenRouter API calls | __construct, call, executeRequest |
| App\Platform\AI\Provider | `app/Platform/AI/Provider.php` | Groq-style provider | __construct, call, executeRequest |
| App\Platform\AI\PromptManager | `app/Platform/AI/PromptManager.php` | Prompt assembly | getPrompt, getModuleSpecificPrompt |
| App\Platform\AI\ResponseFormatter | `app/Platform/AI/ResponseFormatter.php` | Format AI output | formatText, formatDatabaseResults, translateKey |
| App\Platform\AI\ToolExecutor | `app/Platform/AI/ToolExecutor.php` | Execute AI tool calls | execute, searchProducts, searchCustomers, searchSuppliers, searchInvoices, createCustomer, createSupplier, backupDatabase |
| App\Platform\AI\AIProviderInterface | `app/Platform/AI/AIProviderInterface.php` | Provider contract | call |
| App\Platform\AI\Insights\DTO\InsightDTO | `app/Platform/AI/Insights/DTO/InsightDTO.php` | Insight data object | __construct, generateFingerprint, toArray, fromArray |
| App\Platform\AI\Insights\Collectors\* | `app/Platform/AI/Insights/Collectors/*.php` | Collect metrics | collect() |
| App\Platform\AI\Insights\Rules\RuleEngine | `app/Platform/AI/Insights/Rules/RuleEngine.php` | Evaluate rules | __construct, evaluateAll |
| App\Platform\AI\Insights\Rules\*Rule | `app/Platform/AI/Insights/Rules/*Rule.php` | Specific rule | evaluate() |
| App\Platform\AI\Insights\Repository\InsightRepository | `app/Platform/AI/Insights/Repository/InsightRepository.php` | Persist insights | save, getActiveInsights, getUnreadCount, getCriticalCount, getTodayCount, markAsRead, resolve, clearResolvedOlderThanDays |
| App\Platform\AI\Insights\Scheduler\InsightScheduler | `app/Platform/AI/Insights/Scheduler/InsightScheduler.php` | Schedule/run insights | __construct, shouldRun, run, collectAllData |
| App\Platform\AI\Insights\Formatter\InsightFormatter | `app/Platform/AI/Insights/Formatter/InsightFormatter.php` | Format insights | __construct, format |
| App\Platform\AI\Insights\Widgets\InsightsWidget | `app/Platform/AI/Insights/Widgets/InsightsWidget.php` | Render dashboard widget | render |
| App\Services\PdfService | `app/Services/PdfService.php` | Dompdf wrapper | __construct, createDompdf, stream, output |
| App\Templates\SalesInvoice | `app/Templates/SalesInvoice.php` | Sales invoice render/stream | __construct, renderHtml, stream |
| App\Templates\PurchasesInvoice | `app/Templates/PurchasesInvoice.php` | Purchase invoice render/stream | __construct, renderHtml, stream |
| App\Templates\ReturnInvoice | `app/Templates/ReturnInvoice.php` | Return invoice render/stream | __construct, renderHtml, stream |

All listed methods were detected by signature grep and should be treated as VERIFIED for existence/signature; behavior notes are PARTIALLY VERIFIED unless read.
